## Basic Structure

Every spec needs a path, HTTP method, and at least one expectation:

```yaml
show_user:
  path: /users/1
  method: GET  # Optional for GET requests
  expectations:
  - expect:
      status: 200
```

## Testing Response Headers

Validate HTTP response headers with exact values, patterns, or matchers:

```yaml
create_user:
  path: /users
  method: POST
  expectations:
  - expect:
      status: 201
      headers:
        Content-Type: "application/json"
        Location: /\/users\/\d+/
        X-Request-ID: /^[0-9a-f-]{36}$/
        Cache-Control: kind_of.string
```

Header testing supports:
- **Exact values**: `"application/json"`
- **Regular expressions**: `/pattern/flags`
- **RSpec matchers**: `kind_of.string`, `matcher.include`
- **Compound matchers**: `matcher.and` for complex validation

For advanced header validation including compound matchers, see [Advanced Matchers](Advanced-Matchers).

## Testing Response Data

Use the `json` key to test JSON responses, which can be structured as a Hash:

```yaml
show_user:
  path: /users/1
  expectations:
  - expect:
      status: 200
      json:
        id: 1
        name: kind_of.string
        role: admin
```

Or as an Array:
```yaml
list_tags:
  path: /tags
  expectations:
  - expect:
      status: 200
      json:
      - id: 1
        name: "featured"
      - id: 2
        name: "new"
```

## Array and Hash Matching Behavior

To make tests resilient to API additions while still ensuring the important parts of the structure match exactly, SpecForge uses flexible matching for hashes and strict matching for arrays by default:

```yaml
get_users:
  path: /users
  expectations:
  - expect:
      status: 200
      json:
        # Hash matching is flexible - specified keys must exist, extra keys are allowed
        metadata:
          version: "2.0"
          status: "ok"
        # Array matching is strict - exact structure is expected
        users:
        - id: kind_of.integer
          name: kind_of.string
        - id: kind_of.integer
          name: kind_of.string
```

This means:
- **Hashes**: All specified keys must exist with matching values, but additional keys are allowed (uses the `include` matcher underneath)
- **Arrays**: The array must contain exactly the specified number of elements (uses the `contain_exactly` matcher underneath)

These rules apply to both top-level responses and nested structures. For example, if your response is a top-level array, you can test it directly:

```yaml
expect:
  status: 200
  json:
  - id: 1
    name: "Tag 1"
  - id: 2
    name: "Tag 2"
```

However, if you need strict hash matching, use the explicit `matcher.match` operator:

```yaml
json:
  user:
    matcher.match:
      id: 1
      name: "John"
      role: "admin"
    # This will fail if the response contains any additional keys
```

## Multiple Expectations

Each expectation can override any spec-level setting:

```yaml
show_user:
  path: /users/1
  expectations:
  - expect:
      status: 200
      json:
        id: 1
        role: admin
  - path: /users/999  # Overrides spec-level path
    expect:
      status: 404
```

## Request Data

Add query parameters and body data:

```yaml
create_user:
  path: /users
  method: POST
  query:  # or "params" if you prefer
    team_id: 123
  body:   # or "data" if you prefer
    name: John Doe
    email: john@example.com
  expectations:
  - expect:
      status: 201
```

## Path Parameters

Use placeholders for dynamic path parameters:

```yaml
show_user:
  path: /users/{id}  # Use {id} or :id
  query:
    id: 1  # Replaces the placeholder
  expectations:
  - expect:
      status: 200
```

## Named Expectations

You can add names to your expectations to make them more readable and easier to target when running tests:

```yaml
create_user:
  path: /users
  method: POST
  expectations:
  - name: "Creates a user successfully"
    expect:
      status: 201
  - name: "Validates required fields"
    body: {}  # Empty body
    expect:
      status: 422
```

When running named expectations, reference them by name:

```bash
spec_forge users:create_user:'POST /users - Creates a user successfully'
```

## Tests as Documentation Foundation

Your tests automatically become the foundation for OpenAPI documentation. The structure you define here - paths, methods, request/response examples, headers - gets captured and can be enhanced through configuration files to create professional API documentation.

This means every test you write serves double duty: validating your API behavior and documenting how your API works.
