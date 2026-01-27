# Step Reference

Complete reference for all step configuration in SpecForge blueprints. For a conceptual introduction, see [Writing Tests](Writing-Tests).

---

## Expressions

Expressions are dynamic values evaluated at runtime using the `{{ }}` syntax. They're the foundation of SpecForge's flexibility.

```yaml
email: "{{ faker.internet.email }}"
url: "/users/{{ user_id }}"
token: "{{ response.body.auth_token }}"
```

### Expression Prefixes

Each prefix has specific rules about where and how it can be used.

**`faker.` — Generate fake data**

```yaml
# Value position (no arguments)
email: "{{ faker.internet.email }}"
name: "{{ faker.name.name }}"

# Key position (with arguments)
faker.number.between:
  from: 1
  to: 100
```

**`factories.` — FactoryBot objects**

```yaml
# Value position only
user_id: "{{ factories.user.id }}"
company: "{{ factories.user.company.name }}"
```

**`response.` and `request.` — Current request/response data**

```yaml
# Value position only (available during store: evaluation)
store:
  user_id: "{{ response.body.id }}"
  location: "{{ response.headers.location }}"
  endpoint: "{{ request.url }}"
```

**`env.` — Environment variables**

```yaml
# Value position only
password: "{{ env.TEST_PASSWORD }}"
api_key: "{{ env.API_KEY }}"
```

**`kind_of.` — Type matchers**

```yaml
# Value position only
id: "{{ kind_of.integer }}"
name: "{{ kind_of.string }}"
metadata: "{{ kind_of.hash }}"
```

**`be.` — Predicate and comparison matchers**

```yaml
# Value position (no arguments)
active: "{{ be.true }}"
deleted: "{{ be.false }}"
description: "{{ be.nil }}"
tags: "{{ be.empty }}"

# Hash form (with arguments)
count:
  be.greater_than: 0
rating:
  be.between: [1, 5]
```

**`matcher.` — RSpec matchers (always hash form)**

```yaml
# Hash form only
tags:
  matcher.include: "featured"
email:
  matcher.match: /@example\.com$/

# Regex shorthand (no matcher. needed)
email: /@example\.com$/
```

**`generate.` — Data generation (key position only)**

```yaml
# Key position only
generate.array:
  count: 3
  value:
    id: "{{ index }}"
```

**Plain variables — Local variable lookup**

```yaml
# Any name without a prefix looks up local variables (from store:)
url: "/users/{{ user_id }}"
token: "{{ auth_token }}"
```

### Value Position vs Key Position

**Value position** (right side of `:`) — Use `{{ }}`:

```yaml
email: "{{ faker.internet.email }}"
id: "{{ user_id }}"
active: "{{ be.true }}"
```

**Key position** (left side of `:`) — No `{{ }}`:

```yaml
faker.number.between:
  from: 1
  to: 100

generate.array:
  count: 3
  value:
    id: "{{ index }}"
```

### Matchers With Arguments

Expressions do **not** support function arguments. For matchers that need arguments, use hash form:

```yaml
# ❌ Wrong — no function calls in {{ }}
count: "{{ be.greater_than(5) }}"

# ✅ Right — use hash form
count:
  be.greater_than: 5
```

```yaml
# ❌ Wrong
tags: "{{ matcher.include('featured') }}"

# ✅ Right
tags:
  matcher.include: "featured"
```

### Dot Notation

Access nested data with dots:

```yaml
# Hash access
name: "{{ user.profile.name }}"

# Array access (zero-indexed)
first_post: "{{ user.posts.0.title }}"
second_comment: "{{ post.comments.1.text }}"
```

---

## Step Configuration Overview

| Option | Purpose |
|--------|---------|
| `name` | Human-readable identifier (shown in output) |
| `debug` | Trigger breakpoint (aliases: `pry`, `breakpoint`) |
| `tags` | Labels for filtering |
| `documentation` | Include/exclude from OpenAPI generation (boolean, default: true) |
| `request` | HTTP request configuration |
| `expect` | Response validation (alias: `expects`) |
| `store` | Save values for later steps |
| `hook` | Lifecycle callbacks |
| `call` | Execute a registered callback |
| `include` | Inject steps from other files |
| `steps` | Nested child steps |
| `shared` | Configuration inherited by nested steps |

---

## Core Options

### `name`

Human-readable step identifier, shown in test output.

```yaml
- name: "Create new user account"
```

### `debug`

Triggers a breakpoint for this step. Does **not** inherit to nested steps.

```yaml
- name: "Debug this step"
  debug: true
```

**Aliases:** `pry`, `breakpoint`

Configure the handler in `forge_helper.rb`:

```ruby
SpecForge.configure do |config|
  config.on_debug do |context|
    # context contains: step, variables, etc.
    binding.pry
  end
end
```

The callback receives the current context as its first argument (if arity allows).

### `tags`

Labels for organizing and filtering steps. Tags cascade to nested steps.

```yaml
- name: "Health check"
  tags: [critical, monitoring]
```

```yaml
- name: "Admin operations"
  tags: [admin]
  steps:
  - name: "List users"      # Inherits 'admin' tag
    request:
      url: /admin/users
```

**Including files with tags:**

```yaml
- tags: [setup, auth]
  include: auth_setup       # All included steps get these tags
```

**CLI filtering:**

```bash
spec_forge run --tags critical
spec_forge run --tags users,auth
spec_forge run --skip-tags admin
spec_forge run --tags critical --skip-tags experimental
```

### `documentation`

Controls whether this step appears in generated OpenAPI docs.

```yaml
- name: "Setup (exclude from docs)"
  documentation: false
  request:
    url: /internal/setup

- name: "Public endpoint"
  documentation: true     # Default
  request:
    url: /users
```

---

## Request Configuration

The `request:` option defines the HTTP request to send.

### Request Options

| Option | Description | Default | Aliases |
|--------|-------------|---------|---------|
| `url` | Request path (required) | - | `path` |
| `http_verb` | HTTP method | `GET` | `method` |
| `json` | JSON request body | - | - |
| `body` | Raw request body | - | `raw` |
| `headers` | HTTP headers | `{}` | - |
| `query` | Query parameters | `{}` | `params` |
| `base_url` | Override configured base URL | - | - |

### Examples

**GET request:**

```yaml
request:
  url: /users
```

**POST with JSON:**

```yaml
request:
  url: /users
  http_verb: POST
  json:
    name: "Jane Smith"
    email: "jane@example.com"
```

**Headers and query:**

```yaml
request:
  url: /search
  headers:
    Authorization: "Bearer {{ token }}"
  query:
    q: "test"
    limit: 10
```

**Dynamic URL:**

```yaml
request:
  url: "/users/{{ user_id }}/posts/{{ post_id }}"
```

---

## Response Validation

The `expect:` option defines assertions. Each array item runs as a separate test.

**Alias:** `expects`

### Expectation Options

| Option | Description |
|--------|-------------|
| `status` | Expected HTTP status code |
| `headers` | Expected response headers |
| `json` | JSON body validation |
| `raw` | Raw body validation |

### Examples

**Status check:**

```yaml
expect:
- status: 200
```

**Multiple tests:**

```yaml
expect:
- status: 200
- headers:
    Content-Type: "application/json"
- json:
    shape:
      id: integer
```

**Header validation:**

```yaml
expect:
- headers:
    Content-Type: "application/json"
    X-Request-ID: "{{ kind_of.string }}"
    Cache-Control:
      matcher.include: "no-cache"
```

**Raw body validation:**

```yaml
# For non-JSON responses (HTML, XML, plain text)
expect:
- status: 200
  raw: "OK"

# With matcher
expect:
- raw:
    matcher.include: "<title>Welcome</title>"
```

---

## JSON Validation

Three modes for validating JSON responses. Use `shape:` for most cases.

### Simple Form: `shape:`

Validates field types. Only accepts type names — expressions like `{{ kind_of.integer }}` are **not** supported here.

**Object validation:**

```yaml
# Response: {"id": 123, "email": "alice@test.com", "active": true}
json:
  shape:
    id: integer
    email: string
    active: boolean
```

**Nested object:**

```yaml
# Response: {"id": 1, "user": {"name": "Alice", "role": "admin"}}
json:
  shape:
    id: integer
    user:
      name: string
      role: string
```

**Array of objects:**

```yaml
# Response: [{"id": 1, "name": "Alice"}, {"id": 2, "name": "Bob"}]
json:
  shape:
    - id: integer
      name: string
```

**Important — Array behavior is context-sensitive:**
- **Single item** = Pattern (all elements must match)
- **Multiple items** = Positional (element N matches pattern N)

```yaml
# Pattern: ALL items must have id and name
# Response: [{"id": 1, "name": "A"}, {"id": 2, "name": "B"}, ...]
json:
  shape:
    - id: integer
      name: string

# Positional: First element has id, second has count
# Response: [{"id": 1}, {"count": 5}]
json:
  shape:
    - id: integer
    - count: integer
```

**Array of primitives:**

```yaml
# Response: {"tags": ["ruby", "api", "testing"]}
json:
  shape:
    tags: [string]
```

**Nullable fields:**

```yaml
# Response: {"id": 1, "nickname": null, "metadata": null}
json:
  shape:
    id: integer
    nickname: ?string      # String or null
    metadata: ?hash        # Hash or null
```

**Available types:**

| Type | Aliases | Matches |
|------|---------|---------|
| `string` | - | String |
| `integer` | - | Integer |
| `float` | - | Float |
| `number` | `numeric` | Integer or Float |
| `boolean` | `bool` | true/false |
| `hash` | `object` | Hash/Object |
| `array` | - | Array |
| `nil` | `null` | nil/null |

Prefix any type with `?` to make it nullable.

---

### Advanced Form: `schema:`

Explicit structure control for edge cases. Only accepts type names — expressions are **not** supported.

**Note:** If both `shape:` and `schema:` are defined, `shape:` is ignored.

**Positional/tuple array:**

```yaml
# Response: [200, "OK", {"success": true}]
json:
  schema:
    type: array
    structure:
      - integer       # Index 0
      - string        # Index 1
      - hash          # Index 2
```

**Understanding `structure` vs `pattern`:**

`structure` — Defines hash keys OR positional array elements:

```yaml
# Hash structure: keys map to types
# Response: {"id": 1, "name": "Alice", "meta": {"created": "2024-01-01"}}
json:
  schema:
    type: hash
    structure:
      id: integer
      name: string
      meta:
        type: hash
        structure:
          created: string

# Array structure: positional matching
# Response: [100, "status", {"ok": true}]
json:
  schema:
    type: array
    structure:
      - integer
      - string
      - hash
```

`pattern` — Repeating element pattern (all elements must match):

```yaml
# Response: [{"id": 1}, {"id": 2}, {"id": 3}]
json:
  schema:
    type: array
    pattern:
      type: hash
      structure:
        id: integer
```

**Nested example:**

```yaml
# Response: {"users": [{"id": 1, "name": "Alice"}, {"id": 2, "name": "Bob"}]}
json:
  schema:
    type: hash
    structure:
      users:
        type: array
        pattern:
          type: hash
          structure:
            id: integer
            name: string
```

**Key difference:**
- `structure` on array = positional (element 0, 1, 2...)
- `pattern` on array = repeating (all match same schema)

---

### `content:` — Value Matching

Validates specific values. Supports expressions and matchers.

```yaml
# Response: {"status": "active", "role": "admin", "id": 42}
json:
  content:
    status: "active"
    role: "{{ expected_role }}"
    id: "{{ user_id }}"
```

**With matchers:**

```yaml
json:
  content:
    email:
      matcher.match: /@example\.com$/
    tags:
      matcher.include: "featured"
    count:
      be.greater_than: 0
```

**Array content:**

```yaml
# Response: [{"id": 1, "name": "Alice"}, {"id": 2, "name": "Bob"}]
json:
  content:
    - id: 1
      name: "Alice"
    - id: 2
      name: "Bob"
```

**Combine with shape:**

```yaml
json:
  shape:
    id: integer
    name: string
  content:
    status: "active"
```

---

### `size:` — Collection Size

```yaml
# Exactly 10 items
json:
  size: 10

# At least 1 item
json:
  size:
    be.greater_than: 0
```

---

## Variable Storage

The `store:` option saves values as local variables.

### Setting Variables

```yaml
- store:
    base_email: "test@example.com"
    default_role: "user"
```

### Capturing Response Values

When a step has `request:`, SpecForge temporarily adds `request` and `response` to local variables:

```yaml
- name: "Create user"
  request:
    url: /users
    http_verb: POST
    json:
      name: "Jane"
  store:
    user_id: "{{ response.body.id }}"
    location: "{{ response.headers.location }}"
```

These exist only during `store:` evaluation — they're removed after the step completes.

### Reserved Variable Names

`request`, `response`, and `index` are reserved. If you define them, they will be overwritten when SpecForge needs them, then deleted — your values are **not** restored.

---

## Lifecycle Hooks

### Available Hooks

| Hook | When |
|------|------|
| `before_forge` | Once before all blueprints |
| `after_forge` | Once after all blueprints |
| `before_blueprint` | Before each blueprint file |
| `after_blueprint` | After each blueprint file |
| `before_step` | Before each step |
| `after_step` | After each step |

### Usage

Register in `forge_helper.rb`:

```ruby
SpecForge.configure do |config|
  config.register_callback(:seed_db) do |context|
    # Setup code
  end
end
```

Reference in blueprints:

```yaml
- hook:
    before_blueprint: seed_db
    after_blueprint: cleanup
```

### Hook Inheritance

Use `shared:` to apply hooks to nested steps:

```yaml
- shared:
    hook:
      before_step: start_transaction
      after_step: rollback
  steps:
  - name: "Test 1"
    request:
      url: /test
```

See [Callbacks](Callbacks) for more details.

---

## Calling Callbacks Directly

Execute a callback immediately:

```yaml
- call: seed_test_data
```

### With Arguments

```yaml
- call:
    name: create_users
    arguments:
      count: 10
      role: "admin"
```

---

## Including Files

The `include:` option injects steps from other blueprints at load-time.

```yaml
# blueprints/auth_setup.yml
- name: "Login"
  request:
    url: /auth/login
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
    email: "admin@example.com"

- include: auth_setup

- name: "Protected request"
  request:
    url: /protected
    headers:
      Authorization: "Bearer {{ token }}"
```

**What happens:** The include is replaced with actual steps:

```yaml
# Effective result after loading:
- store:
    email: "admin@example.com"

# ↓ Injected from auth_setup.yml
- name: "Login"
  request:
    url: /auth/login
    ...
# ↑ End included content

- name: "Protected request"
  ...
```

### Multiple Includes

```yaml
- include:
  - auth_setup
  - seed_data
```

### Restrictions

`include:` cannot combine with other step configuration:

```yaml
# ❌ Wrong
- include: auth_setup
  request:
    headers:
      X-Custom: "value"

# ✅ Right - wrap in steps
- steps:
  - include: auth_setup
  - name: "More steps"
    request:
      url: /more
```

---

## Grouping Steps

### Nesting with `steps:`

```yaml
- name: "User operations"
  steps:
  - name: "Create"
    request:
      url: /users
      http_verb: POST

  - name: "Delete"
    request:
      url: "/users/{{ user_id }}"
      http_verb: DELETE
```

### Inheritance with `shared:`

Pass configuration to all nested steps:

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

  - name: "Update profile"
    request:
      url: /me
      http_verb: PUT
```

**What can be shared:**

```yaml
shared:
  request:        # All request options
    base_url: "..."
    url: "..."
    http_verb: "..."
    headers: {}
    query: {}
    json: {}
  hook:           # Lifecycle hooks
    before_step: callback_name
    after_step: callback_name
```

**Inheritance rules:**
- `headers`, `query` **merge** (child wins conflicts)
- `url`, `http_verb`, `base_url`, `json` **replace**
- `hook` callbacks **combine**

---

## Quick Reference

### Step Structure

```yaml
- name: "Step name"
  request:
    url: /path
    http_verb: POST
    json: {}
    headers: {}
    query: {}
  expect:
  - status: 200
    json:
      shape: {}
      content: {}
  store:
    var: "{{ response.body.field }}"
```

### Validation Summary

| Mode | Purpose | Supports Expressions? |
|------|---------|----------------------|
| `shape:` | Type checking | No — types only |
| `schema:` | Explicit structure | No — types only |
| `content:` | Value matching | Yes |

### Matchers (hash form)

```yaml
field:
  be.greater_than: 5
field:
  matcher.include: "value"
```

### Reserved Variables

- `request` — Set during request steps
- `response` — Set during request steps
- `index` — Set during `generate.array`
