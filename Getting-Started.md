# Getting Started

This guide walks you through installing SpecForge and creating your first API workflow.

> **Upgrading from 0.7?** The syntax has changed significantly in 1.0. See the **[Migration Guide](Migration-Guide)** before continuing.

## Installation

Add SpecForge to your Gemfile:

```ruby
gem "spec_forge"
```

Then run:

```bash
bundle install
```

Or install directly:

```bash
gem install spec_forge
```

## Initial Setup

Initialize your project structure:

```bash
spec_forge init
```

This creates the `spec_forge` directory containing:

- `blueprints/` - Your workflow files (YAML)
- `factories/` - Test data definitions (optional)
- `openapi/` - Documentation configuration (optional)
- `forge_helper.rb` - Central configuration

## Basic Configuration

Open `spec_forge/forge_helper.rb` and set your API's base URL:

```ruby
SpecForge.configure do |config|
  config.base_url = "http://localhost:3000"
end
```

That's the minimum configuration needed. SpecForge handles Content-Type headers automatically based on your request body.

## Your First Blueprint

Create a new blueprint file:

```bash
spec_forge new blueprint users
```

This creates `spec_forge/blueprints/users.yml`. Replace its contents with:

```yaml
- name: "Get user"
  request:
    url: /users/1
  expect:
  - status: 200
    json:
      shape:
        id: integer
        name: string
        email: string
```

**What's happening here?**

- The file contains an array of **steps** (each `-` starts a new step)
- Each step has a `name`, a `request`, and `expect`ations
- `shape:` validates the response structure - `id` must be an integer, `name` and `email` must be strings
- No `http_verb` specified means GET (the default)

## Run It

```bash
spec_forge run
```

You'll see output like:

```
..

1 blueprint, 1 step, 1 expectation, 0 failures

Finished in 0.012s
```

For more detail, add verbosity:

```bash
spec_forge run --verbose
```

```
[users] Setup ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[users:01] Get user ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  → GET /users/1
  ✓ (2/2 passed)
```

## Generate Documentation

Your workflows can become OpenAPI documentation:

```bash
spec_forge docs
```

To view it in your browser:

```bash
spec_forge serve
```

Visit `http://localhost:8080` to see your API documentation in Swagger UI.

## Building a Workflow

The real power of SpecForge is **sequential workflows** where steps build on each other. Let's create a more realistic example:

```yaml
# spec_forge/blueprints/posts.yml
- name: "Create a post"
  request:
    url: /posts
    http_verb: POST
    json:
      title: "My First Post"
      content: "Hello, world!"
  expect:
  - status: 201
    json:
      shape:
        id: integer
        title: string
  store:
    post_id: "{{ response.body.id }}"

- name: "Verify post was created"
  request:
    url: "/posts/{{ post_id }}"
  expect:
  - status: 200
    json:
      content:
        title: "My First Post"
```

**Key concepts:**

1. **Sequential execution**: Steps run in order, top to bottom
2. **Variable storage**: `store:` captures values from the response
3. **String interpolation**: `{{ post_id }}` references stored values
4. **Validation modes**: `shape:` checks types, `content:` checks exact values

## Using Dynamic Data

SpecForge integrates with Faker for realistic test data:

```yaml
- name: "Create user with random data"
  request:
    url: /users
    http_verb: POST
    json:
      name: "{{ faker.name.name }}"
      email: "{{ faker.internet.email }}"
  expect:
  - status: 201
    json:
      shape:
        id: integer
        name: string
        email: string
  store:
    user_id: "{{ response.body.id }}"
    user_email: "{{ response.body.email }}"

- name: "Fetch created user"
  request:
    url: "/users/{{ user_id }}"
  expect:
  - status: 200
    json:
      content:
        email: "{{ user_email }}"
```

You can also use FactoryBot for complex test objects. See [Factory Support](Factory-Support) for details.

## Sharing Configuration

When multiple steps need the same headers (like authentication), use nesting with `shared:`:

```yaml
- name: "Login"
  request:
    url: /auth/login
    http_verb: POST
    json:
      email: "admin@example.com"
      password: "password123"
  expect:
  - status: 200
  store:
    token: "{{ response.body.token }}"

- name: "Authenticated operations"
  shared:
    request:
      headers:
        Authorization: "Bearer {{ token }}"
  steps:
  - name: "Get profile"
    request:
      url: /me
    expect:
    - status: 200

  - name: "Update profile"
    request:
      url: /me
      http_verb: PUT
      json:
        name: "New Name"
    expect:
    - status: 200
```

The `shared:` wrapper applies configuration to all nested steps. Both "Get profile" and "Update profile" inherit the Authorization header.

## Running Specific Tests

```bash
# Run a specific blueprint
spec_forge run blueprints/users.yml

# Run blueprints matching a tag
spec_forge run --tags smoke

# Skip certain tags
spec_forge run --skip-tags slow
```

Add tags to your steps for filtering:

```yaml
- name: "Critical health check"
  tags: [smoke, critical]
  request:
    url: /health
  expect:
  - status: 200
```

## Verbosity Levels

Control output detail with verbosity flags:

| Flag | Level | Shows |
|------|-------|-------|
| (none) | 0 | Minimal, dots for progress, summary only |
| `--verbose` | 1 | All steps with pass/fail status |
| `--debug` | 2 | Add request/response for failures |
| `--trace` | 3 | Show request/response for all steps |

## Next Steps

You've got the basics! Here's where to go next:

- **[Writing Tests](Writing-Tests)** - Complete syntax reference for steps, validation, and organization
- **[Configuration](Configuration)** - Global variables, framework integration, and advanced setup
- **[Dynamic Features](Dynamic-Features)** - Faker, FactoryBot, transformations, and data generation
- **[Callbacks](Callbacks)** - Hook into the test lifecycle with custom Ruby code
- **[Running Tests](Running-Tests)** - All CLI options and filtering strategies
- **[Documentation Generation](Documentation-Generation)** - Customize your OpenAPI output
