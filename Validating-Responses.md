# Validating Responses

This guide covers everything you need to know about validating JSON responses in SpecForge. For quick reference, see [Step Reference - JSON Validation](Step-Reference#json-validation).

## Choosing Your Approach

SpecForge offers three validation modes:

| Mode | Purpose | Use When |
|------|---------|----------|
| `shape:` | Type checking | You care that fields exist with correct types |
| `schema:` | Explicit structure | You need precise control that shape can't express |
| `content:` | Value matching | You care about specific values, not just types |

You can combine `shape:` and `content:` in the same expectation. If you define both `shape:` and `schema:`, only `schema:` runs.

---

## Shape Validation

`shape:` is the workhorse -- use it for most type validation. It accepts only type names, not expressions.

### Basic Objects

```yaml
# Response: {"id": 123, "email": "alice@test.com", "active": true}
json:
  shape:
    id: integer
    email: string
    active: boolean
```

### Nested Objects

```yaml
# Response: {"id": 1, "user": {"name": "Alice", "role": "admin"}}
json:
  shape:
    id: integer
    user:
      name: string
      role: string
```

Nesting works to any depth:

```yaml
# Response: {"company": {"address": {"city": "NYC", "geo": {"lat": 40.7, "lng": -74.0}}}}
json:
  shape:
    company:
      address:
        city: string
        geo:
          lat: float
          lng: float
```

### Arrays

When the response is an array at the root level, wrap your shape in an array:

```yaml
# Response: [{"id": 1, "name": "Alice"}, {"id": 2, "name": "Bob"}]
json:
  shape:
    - id: integer
      name: string
```

**Array behavior depends on item count:**

- **Single item** = Pattern (all elements must match this shape)
- **Multiple items** = Positional (element N matches item N)

```yaml
# Pattern: ALL items must have id and name
# Response: [{"id": 1, "name": "A"}, {"id": 2, "name": "B"}, ...]
json:
  shape:
    - id: integer
      name: string

# Positional: First has id, second has count, third has data
# Response: [{"id": 1}, {"count": 5}, {"data": "..."}]
json:
  shape:
    - id: integer
    - count: integer
    - data: string
```

### Arrays Inside Objects

```yaml
# Response: {"users": [{"id": 1}, {"id": 2}], "count": 2}
json:
  shape:
    users:
      - id: integer
    count: integer
```

### Type Flags

Two flags modify type behavior:

| Flag | Meaning | Example |
|------|---------|---------|
| `?` | Nullable (value can be null) | `?string` |
| `*` | Optional (key can be missing) | `*string` |

Flags combine in any order:

```yaml
json:
  shape:
    id: integer           # Required, non-null
    name: string          # Required, non-null
    deleted_at: ?string   # Required, can be null
    nickname: *string     # Optional, non-null if present
    bio: *?string         # Optional, can be null if present
```

**Behavior matrix:**

| Syntax | Key Missing | Value Null | Value Present |
|--------|-------------|------------|---------------|
| `string` | [x] Fail | [x] Fail | [ok] Pass |
| `?string` | [x] Fail | [ok] Pass | [ok] Pass |
| `*string` | [ok] Pass | [x] Fail | [ok] Pass |
| `*?string` | [ok] Pass | [ok] Pass | [ok] Pass |

### Available Types

| Type | Aliases | Matches |
|------|---------|---------|
| `string` | -- | String |
| `integer` | -- | Integer |
| `float` | -- | Float |
| `number` | `numeric` | Integer or Float |
| `boolean` | `bool` | true/false |
| `hash` | `object` | Hash/Object |
| `array` | -- | Array |
| `nil` | `null` | nil/null |

---

## Schema Validation

`schema:` provides explicit structure control. Use it when you need precision that `shape:` can't express -- or when you prefer verbose clarity.

### When to Use Schema

Most cases work fine with `shape:`. Reach for `schema:` when:

- You need union types (a field that can be string OR integer)
- You want explicit `pattern` vs `structure` control on arrays
- You prefer the verbose, self-documenting style

### The structure vs pattern Distinction

This is the key concept:

- **`structure`** -- Positional. Element 0 matches item 0, element 1 matches item 1, etc.
- **`pattern`** -- Repeating. Every element matches the same schema.

### Positional Arrays (Tuples)

```yaml
# Response: [200, "OK", {"success": true}]
json:
  schema:
    type: array
    structure:
      - integer
      - string
      - hash

# Equivalent shape:
json:
  shape:
    - integer
    - string
    - success: bool
```

### Repeating Arrays

```yaml
# Response: [{"id": 1}, {"id": 2}, {"id": 3}]
json:
  schema:
    type: array
    pattern:
      type: hash
      structure:
        id: integer

# Equivalent shape:
json:
  shape:
    - id: integer
```

### Hash Structure

```yaml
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

# Equivalent shape:
json:
  shape:
    id: integer
    name: string
    meta:
      created: string
```

### Optional and Nullable in Schema

Schema supports explicit keys alongside type flags:

```yaml
# Response: {"id": 1, "bio": null}
# Or: {"id": 1}
json:
  schema:
    type: hash
    structure:
      id:
        type: integer
      bio:
        type: "*?string"

# Also valid:
json:
  schema:
    type: hash
    structure:
      id:
        type: integer
      bio:
        type: string
        optional: true
        nullable: true

# Equivalent shape:
json:
  shape:
    id: integer
    bio: *?string
```

### Union Types

Schema supports union types -- a field that can be one of several types. Use an array for `type:` (or the alias `types:`):

```yaml
# Response: {"id": 1, "value": "hello"}
# Or: {"id": 1, "value": 42}
json:
  schema:
    type: hash
    structure:
      id:
        type: integer
      value:
        type: [string, integer]

# Using the `types:` alias:
json:
  schema:
    type: hash
    structure:
      value:
        types: [string, integer, nil]
```

This is schema-only -- `shape:` can't express union types since arrays are already used for positional/pattern validation.

### Deeply Nested Structures

Here's where the contrast becomes clear:

```yaml
# Response: {"data": {"users": [{"id": 1, "profile": {"name": "Alice"}}]}}

# Schema version (explicit):
json:
  schema:
    type: hash
    structure:
      data:
        type: hash
        structure:
          users:
            type: array
            pattern:
              type: hash
              structure:
                id: integer
                profile:
                  type: hash
                  structure:
                    name: string

# Shape version (concise):
json:
  shape:
    data:
      users:
        - id: integer
          profile:
            name: string
```

---

## Content Validation

`content:` validates actual values. Unlike `shape:` and `schema:`, it supports expressions and matchers.

### Exact Values

```yaml
# Response: {"status": "active", "role": "admin"}
json:
  content:
    status: "active"
    role: "admin"
```

### Using Variables

```yaml
# Response: {"id": 42, "owner_id": 42}
json:
  content:
    id: "{{ created_user_id }}"
    owner_id: "{{ created_user_id }}"
```

### Using Matchers

```yaml
json:
  content:
    email: /@example\.com$/
    tags:
      matcher.include: "featured"
    count:
      be.greater_than: 0
    rating:
      be.between: [1, 5]
```

### Partial Matching

`content:` only checks the fields you specify. Extra fields in the response are ignored:

```yaml
# Response: {"id": 1, "name": "Alice", "email": "...", "created_at": "..."}
# This passes -- we only check status
json:
  content:
    status: "active"
```

---

## Combining Modes

### Shape + Content

Check types for structure, specific values for important fields:

```yaml
json:
  shape:
    id: integer
    name: string
    email: string
    role: string
  content:
    role: "admin"
    email: /@company\.com$/
```

### Size Validation

Check collection size with `size:`:

```yaml
# Exactly 10 items
json:
  size: 10

# At least 1 item
json:
  size:
    be.greater_than: 0

# Combined with shape
json:
  size:
    be.between: [1, 100]
  shape:
    - id: integer
      name: string
```

---

## Real-World Patterns

### Paginated Responses

```yaml
# Response: {
#   "data": [{"id": 1}, {"id": 2}],
#   "meta": {"page": 1, "per_page": 20, "total": 47}
# }
json:
  shape:
    data:
      - id: integer
    meta:
      page: integer
      per_page: integer
      total: integer
  content:
    meta:
      page: 1
```

### Error Responses

```yaml
# Response: {
#   "error": "Validation failed",
#   "code": "validation_error",
#   "details": ["Name is required", "Email is invalid"]
# }
- name: "Invalid request returns error"
  request:
    url: /users
    http_verb: POST
    json: {}
  expect:
  - status: 422
    json:
      shape:
        error: string
        code: string
        details: *array
      content:
        code: "validation_error"
```

### Nested Resources

```yaml
# Response: {
#   "post": {
#     "id": 1,
#     "title": "Hello",
#     "author": {"id": 5, "name": "Alice"},
#     "comments": [
#       {"id": 10, "body": "Great!", "user": {"id": 6, "name": "Bob"}}
#     ]
#   }
# }
json:
  shape:
    post:
      id: integer
      title: string
      author:
        id: integer
        name: string
      comments:
        - id: integer
          body: string
          user:
            id: integer
            name: string
```

### Fields That May Not Exist

Use `*` for fields the API might omit entirely:

```yaml
# Response varies: might have avatar, might not
json:
  shape:
    id: integer
    name: string
    avatar: *string      # Missing = OK, present = must be string
    bio: *?string        # Missing = OK, null = OK, string = OK
```

---

## Understanding Failure Messages

When validation fails, SpecForge shows what went wrong with enough context to fix it. Here's what different failures look like:

**Type mismatch:**
```
JSON shape
  .user.id: expected Integer, got String
    actual: "42"
```

**Missing required field:**
```
JSON shape
  .user.email: missing required key
```

**Unexpected null:**
```
JSON shape
  .user.name: expected String, got NilClass
    actual: null
```

**Wrong value (content validation):**
```
JSON content
  .status: expected: "active"
           got: "pending"
```

**Array size mismatch:**
```
JSON size
  expected: 5
  got: 3
```

**Nested failures show the full path:**
```
JSON shape
  .data.users.0.profile.settings.theme: expected String, got Integer
    actual: 42
```

Use `--debug` when running tests to see the full request/response context alongside these messages.

---

## Quick Reference

### When to Use What

| Scenario | Use |
|----------|-----|
| "Does it have the right types?" | `shape:` |
| "Is this specific value correct?" | `content:` |
| "I need explicit array control" | `schema:` |
| "How many items?" | `size:` |

### Type Flags

| Flag | Meaning |
|------|---------|
| (none) | Required, non-null |
| `?` | Required, nullable |
| `*` | Optional, non-null |
| `*?` or `?*` | Optional, nullable |

### Type Reference

| Type | Aliases |
|------|---------|
| `string` | -- |
| `integer` | -- |
| `float` | -- |
| `number` | `numeric` |
| `boolean` | `bool` |
| `hash` | `object` |
| `array` | -- |
| `nil` | `null` |
