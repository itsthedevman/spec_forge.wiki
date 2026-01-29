# Writing Tests

This guide teaches you how to write SpecForge blueprints. For complete attribute details, see the [Step Reference](Step-Reference).

## How Blueprints Work

A **blueprint** is a YAML file containing an array of **steps** that execute sequentially:

```yaml
# spec_forge/blueprints/users.yml
- name: "Create user"
  request:
    url: /users
    http_verb: POST
    json:
      name: "Jane Smith"
      email: "jane@example.com"
  expect:
  - status: 201
  store:
    user_id: "{{ response.body.id }}"

- name: "Verify user exists"
  request:
    url: "/users/{{ user_id }}"
  expect:
  - status: 200
    json:
      content:
        name: "Jane Smith"
```

**Key concepts:**
- Each `-` starts a new step
- Steps run top-to-bottom
- `store:` captures values, `{{ }}` references them
- Later steps can use values from earlier steps

## The Core Pattern

Most steps follow this pattern:

```yaml
- name: "What this step does"
  request:
    url: /endpoint
    http_verb: POST        # GET is default
    json:                  # Request body
      key: "value"
  expect:                  # Validate response
  - status: 200
    json:
      shape:               # Check types
        id: integer
      content:             # Check values
        status: "active"
  store:                   # Save for later
    id: "{{ response.body.id }}"
```

## Validating Responses

### Check Types with `shape:`

```yaml
expect:
- json:
    shape:
      id: integer
      name: string
      active: boolean
      tags: [string]       # Array of strings
      metadata: ?hash      # Nullable
```

### Check Values with `content:`

```yaml
expect:
- json:
    content:
      status: "active"
      role: "{{ expected_role }}"
      count:
        be.greater_than: 0
```

### Combine Both

```yaml
expect:
- json:
    shape:
      id: integer
      name: string
    content:
      status: "active"
```

See [Step Reference - JSON Validation](Step-Reference#json-validation-modes) for the full details on `shape:`, `content:`, and `schema:`.

## Storing and Using Values

### Set Variables

```yaml
- store:
    base_url: "/api/v1"
    test_email: "test@example.com"
```

### Capture from Responses

```yaml
- name: "Login"
  request:
    url: /auth/login
    http_verb: POST
    json:
      email: "{{ test_email }}"
      password: "{{ env.TEST_PASSWORD }}"
  store:
    token: "{{ response.body.token }}"
    user_id: "{{ response.body.user.id }}"
```

### Use Stored Values

```yaml
- name: "Get profile"
  request:
    url: "/users/{{ user_id }}"
    headers:
      Authorization: "Bearer {{ token }}"
```

### Dot Notation for Nested Data

```yaml
- store:
    user:
      factories.user:

- name: "Access nested data"
  request:
    json:
      name: "{{ user.name }}"
      company: "{{ user.company.name }}"
      # Arrays work too: user.posts.0.title
```

## Sharing Configuration

Use `shared:` to apply configuration to multiple steps:

```yaml
- name: "Authenticated requests"
  shared:
    request:
      headers:
        Authorization: "Bearer {{ token }}"
  steps:
  - name: "Get profile"
    request:
      url: /me
    # Has Authorization header

  - name: "Update profile"
    request:
      url: /me
      http_verb: PUT
      json:
        name: "New Name"
    # Also has Authorization header
```

## Dynamic Data

### Faker

```yaml
- name: "Create user"
  request:
    json:
      name: "{{ faker.name.name }}"
      email: "{{ faker.internet.email }}"
      bio: "{{ faker.lorem.paragraph }}"
```

### FactoryBot

```yaml
- store:
    user: "{{ factories.user }}"

- name: "Use factory data"
  request:
    json:
      author_id: "{{ user.id }}"
      company_id: "{{ user.company.id }}"
```

## Organizing with Tags

```yaml
- name: "Health check"
  tags: [critical, monitoring]
  request:
    url: /health

- name: "Admin operations"
  tags: [admin]
  steps:
  - name: "List users"      # Inherits 'admin' tag
    request:
      url: /admin/users
```

Run selectively:

```bash
spec_forge run --tags critical
spec_forge run --skip-tags admin
```

## Including Other Files

```yaml
# blueprints/auth_setup.yml
- name: "Login"
  request:
    url: /login
    http_verb: POST
    json:
      email: "{{ email }}"
      password: "{{ env.TEST_PASSWORD }}"
  store:
    token: "{{ response.body.token }}"
```

```yaml
# blueprints/users.yml
- store:
    email: "admin@test.com"

- include: auth_setup          # Steps are injected here

- name: "Access protected route"
  request:
    url: /protected
    headers:
      Authorization: "Bearer {{ token }}"
```

## Lifecycle Hooks

Run callbacks at specific points:

```ruby
# forge_helper.rb
SpecForge.configure do |config|
  config.register_callback(:seed_db) do |context|
    seed_database
  end
  
  config.register_callback(:cleanup) do |context|
    cleanup_database
  end
end
```

```yaml
- hook:
    before_blueprint: seed_db
    after_blueprint: cleanup

- name: "Test with seeded data"
  request:
    url: /users
```

See [Callbacks](Callbacks) for full details.

## Complete Example

```yaml
# spec_forge/blueprints/posts_workflow.yml

- hook:
    before_blueprint: seed_database

- store:
    user_email: "author@blog.com"

# Login
- name: "Authenticate"
  request:
    url: /auth/login
    http_verb: POST
    json:
      email: "{{ user_email }}"
      password: "{{ env.AUTHOR_PASSWORD }}"
  expect:
  - status: 200
    json:
      shape:
        token: string
  store:
    token: "{{ response.body.token }}"

# CRUD with shared auth
- name: "Post operations"
  tags: [posts]
  shared:
    request:
      headers:
        Authorization: "Bearer {{ token }}"
  steps:
  - name: "Create post"
    request:
      url: /posts
      http_verb: POST
      json:
        title: "{{ faker.lorem.sentence }}"
        published: false
    expect:
    - status: 201
      json:
        shape:
          id: integer
    store:
      post_id: "{{ response.body.id }}"

  - name: "Publish post"
    request:
      url: "/posts/{{ post_id }}"
      http_verb: PUT
      json:
        published: true
    expect:
    - status: 200
      json:
        content:
          published: true

  - name: "Delete post"
    tags: [destructive]
    request:
      url: "/posts/{{ post_id }}"
      http_verb: DELETE
    expect:
    - status: 204
```

## Next Steps

- **[Step Reference](Step-Reference)** -- Complete configuration reference
- **[Configuration](Configuration)** -- Global variables, base URL, callbacks
- **[Dynamic Features](Dynamic-Features)** -- Faker, FactoryBot, transformations
- **[RSpec Matchers](RSpec-Matchers)** -- Matcher expressions for validation
- **[Running Tests](Running-Tests)** -- CLI options, filtering, verbosity
