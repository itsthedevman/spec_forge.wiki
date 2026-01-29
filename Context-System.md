# Context System

SpecForge manages data through two types of variables: **global** (configuration-defined) and **local** (blueprint-defined). Understanding how they interact is key to writing effective tests.

## Variable Types

| Type | Defined In | Scope | Persists Across |
|------|-----------|-------|-----------------|
| Global | `forge_helper.rb` | All blueprints | Entire test run |
| Local | `store:` in blueprints | Current blueprint | Steps within blueprint |

## Global Variables

Global variables are defined in configuration and available everywhere:

```ruby
# forge_helper.rb
SpecForge.configure do |config|
  config.global_variables = {
    api_version: "v1",
    admin_email: "admin@test.com",
    default_headers: {
      "Accept" => "application/json"
    }
  }
end
```

Access them with `{{ variable_name }}`:

```yaml
- name: "Use global config"
  request:
    url: "/api/{{ api_version }}/users"
    headers:
      X-Admin: "{{ admin_email }}"
```

**Use global variables for:**
- API versions and environment settings
- Shared credentials (use `ENV["SECRET"]` in Ruby config for sensitive values)
- Constants that never change during test execution
- Configuration that applies across all blueprints

## Local Variables

Local variables are defined with `store:` and scoped to the current blueprint.

> ⚠️ **Reserved Names:** Don't use `request`, `response`, or `index` as variable names -- SpecForge overwrites these during execution and your values will be permanently lost. See [Reserved Variable Names](#reserved-variable-names) for details.

```yaml
- store:
    user_email: "test@test.com"
    user_name: "Test User"

- name: "Create user"
  request:
    url: /users
    http_verb: POST
    json:
      email: "{{ user_email }}"
      name: "{{ user_name }}"
```

### Capturing Response Values

When a step has `request:`, SpecForge sets `request` and `response` variables that remain available for the rest of that step:

```yaml
- name: "Create user"
  request:
    url: /users
    http_verb: POST
    json:
      name: "Jane"
  store:
    user_id: "{{ response.body.id }}"
    user_email: "{{ response.body.email }}"
    request_url: "{{ request.url }}"

- name: "Get the user"
  request:
    url: "/users/{{ user_id }}"
```

**Lifecycle:** `request` and `response` are available during `expect:`, `store:`, and `after_step` hooks for that step. They're cleared after the step fully completes -- you cannot access a previous step's response directly.

### Updating Variables

Later `store:` steps overwrite earlier values:

```yaml
- store:
    counter: 1

- name: "First request"
  request:
    url: /count
    query:
      n: "{{ counter }}"    # counter = 1

- store:
    counter: 2

- name: "Second request"
  request:
    url: /count
    query:
      n: "{{ counter }}"    # counter = 2
```

## Variable Lookup

When you reference `{{ variable_name }}`, SpecForge checks:

1. **Local variables first** (from `store:`)
2. **Global variables second** (from `config.global_variables`)

This means local variables can **shadow** global ones:

```yaml
# Global: api_token = "global_secret"

- name: "Uses global"
  request:
    headers:
      Authorization: "Bearer {{ api_token }}"  # "global_secret"

- store:
    api_token: "local_override"

- name: "Uses local"
  request:
    headers:
      Authorization: "Bearer {{ api_token }}"  # "local_override"
```

**Shadowing is scoped to the blueprint** -- other blueprints still see the original global value.

## Reserved Variable Names

These names are reserved and will be overwritten when SpecForge needs them:

| Name | Set When | Contains |
|------|----------|----------|
| `request` | Step has `request:` | Current request data |
| `response` | Step has `request:` | Response status, headers, body |
| `index` | Inside `generate.array` | Current array index |

**Warning:** If you store values in these names, they will be overwritten and then deleted -- your original values are **not** restored.

```yaml
# [x] Don't do this - will be lost
- store:
    response: "my value"

- name: "Makes a request"
  request:
    url: /test
  store:
    # "response" now contains the HTTP response
    # Your "my value" is gone forever
```

## Dot Notation

Access nested data with dots:

```yaml
- store:
    user:
      profile:
        name: "Alice"
        settings:
          theme: "dark"

- name: "Use nested data"
  request:
    json:
      name: "{{ user.profile.name }}"
      theme: "{{ user.profile.settings.theme }}"
```

### Array Access

Use numeric indices (zero-based):

```yaml
- store:
    posts:
      - title: "First"
      - title: "Second"
      - title: "Third"

- name: "Access array elements"
  request:
    json:
      first_title: "{{ posts.0.title }}"     # "First"
      second_title: "{{ posts.1.title }}"    # "Second"
```

### Deep Nesting

Combine hash and array access:

```yaml
- store:
    user_id: "{{ response.body.users.0.profile.settings.notifications.email }}"
```

## Blueprint Isolation

Each blueprint starts with a clean local variable slate:

```yaml
# users.yml
- store:
    token: "user_token"
# token exists only in users.yml

# posts.yml  
- name: "This fails"
  request:
    headers:
      Authorization: "{{ token }}"  # Error: token not defined
```

Global variables are the exception -- they're available everywhere.

## Practical Patterns

### Authentication Flow

```yaml
- store:
    credentials:
      email: "test@example.com"

- name: "Login"
  request:
    url: /auth/login
    http_verb: POST
    json:
      email: "{{ credentials.email }}"
      password: "{{ env.TEST_PASSWORD }}"
  store:
    token: "{{ response.body.token }}"
    user_id: "{{ response.body.user.id }}"

- name: "Authenticated requests"
  shared:
    request:
      headers:
        Authorization: "Bearer {{ token }}"
  steps:
  - name: "Get profile"
    request:
      url: "/users/{{ user_id }}"
```

### Factory Data

```yaml
- store:
    user: "{{ factories.user }}"
    posts:
      factories.post:
        count: 3

- name: "User has posts"
  request:
    url: "/users/{{ user.id }}/posts"
  expect:
  - json:
      size: 3
```

### Building Complex Data

```yaml
- store:
    base_user:
      name: "{{ faker.name.name }}"
      email: "{{ faker.internet.email }}"

- name: "Create with generated data"
  request:
    url: /users
    http_verb: POST
    json:
      name: "{{ base_user.name }}"
      email: "{{ base_user.email }}"
      role: "user"
  store:
    created_user_id: "{{ response.body.id }}"
```

## Debugging Variables

Use `debug: true` to inspect variable state:

```yaml
- store:
    token: "{{ response.body.token }}"

- name: "Debug point"
  debug: true    # Drops into debugger
  request:
    url: /test
```

In the debugger, access `context.variables` to see all current values.

## Related Documentation

- [Configuration](Configuration) -- Global variables setup
- [Step Reference](Step-Reference) -- `store:` syntax details
- [Debugging](Debugging) -- Inspecting variable state
