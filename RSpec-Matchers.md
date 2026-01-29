# RSpec Matchers

SpecForge leverages [RSpec's powerful matchers](https://rspec.info/documentation/3.13/rspec-expectations/RSpec/Matchers.html) to validate responses, making it easy to write flexible yet precise tests.

## Basic Matchers

The simplest form of matching is exact value comparison:

```yaml
- name: "Get user"
  request:
    url: /users/1
  expect:
  - status: 200
    json:
      content:
        id: 1
        name: "John Doe"
        active: true
```

## Regular Expression Matching

Match string values using regular expressions:

```yaml
expect:
- json:
    content:
      email: /@/                    # Matches any string containing @
      slug: /^[a-z0-9-]+$/          # Matches URL-safe slugs
      description: /hello world/i   # Case-insensitive with 'i' flag
```

## The `be.` Prefix

The `be.` prefix provides access to RSpec's predicate and comparison matchers. See [RSpec's `be` matchers](https://rspec.info/documentation/3.13/rspec-expectations/RSpec/Matchers.html#be-instance_method) for more details.

### Predicate Matchers (No Arguments)

Use `{{ }}` syntax for matchers without arguments:

```yaml
expect:
- json:
    content:
      active: "{{ be.true }}"
      deleted: "{{ be.false }}"
      description: "{{ be.nil }}"
      tags: "{{ be.empty }}"
```

### Comparison Matchers (With Arguments)

Use hash form for matchers that need arguments:

```yaml
expect:
- json:
    content:
      price:
        be.greater_than: 0
      stock:
        be.less_than_or_equal: 100
      rating:
        be.between: [1, 5]
```

**Available comparison matchers:**
- `be.greater_than` / `be.gt`
- `be.greater_than_or_equal` / `be.gte`
- `be.less_than` / `be.lt`
- `be.less_than_or_equal` / `be.lte`
- `be.between` (takes array: `[min, max]`)

## The `kind_of.` Prefix

Validate the type of values using `{{ }}` syntax:

```yaml
expect:
- json:
    content:
      id: "{{ kind_of.integer }}"
      name: "{{ kind_of.string }}"
      metadata: "{{ kind_of.hash }}"
      scores: "{{ kind_of.array }}"
      active: "{{ kind_of.boolean }}"
```

**Available types:** `string`, `integer`, `float`, `numeric`, `boolean`, `array`, `hash`, `nil`

> **Tip:** For validating entire response structures with types, consider using `shape:` instead of checking individual fields with `kind_of.`. See [Writing Tests](Writing-Tests) for details on shape validation.

## The `matcher.` Prefix

The `matcher.` prefix is a **catch-all** that passes through to RSpec's built-in matchers. If a matcher isn't available in `be.` or `kind_of.`, try it here -- it maps directly to RSpec's matcher methods.

These always use hash form:

```yaml
expect:
- json:
    content:
      # Collection contains a value
      tags:
        matcher.include: "featured"

      # Hash has a key
      config:
        matcher.have_key: "version"

      # Size checking
      items:
        matcher.have_size: 5

      # String matching
      email:
        matcher.match: /@example\.com$/
```

For the full list of available matchers, see the [RSpec matchers documentation](https://rspec.info/documentation/3.13/rspec-expectations/RSpec/Matchers.html).

## Common Testing Patterns

### User Object Validation

```yaml
- name: "Get user"
  request:
    url: /users/1
  expect:
  - status: 200
    json:
      content:
        id: "{{ kind_of.integer }}"
        name: "{{ kind_of.string }}"
        email: /@/
        roles:
          matcher.include: "user"
```

### Error Response Validation

```yaml
- name: "Invalid request"
  request:
    url: /users
    http_verb: POST
    json: {}
  expect:
  - status: 422
    json:
      content:
        error: "{{ kind_of.string }}"
        code: "invalid_input"
```

### Collection Validation

```yaml
- name: "List items"
  request:
    url: /items
  expect:
  - status: 200
    json:
      content:
        items:
          matcher.have_size:
            be.greater_than: 0
```

## Compound Matchers

Use `matcher.and` to combine multiple conditions:

```yaml
- name: "Check response headers"
  request:
    url: /api/resource
  expect:
  - status: 200
    headers:
      Content-Type:
        matcher.and:
        - matcher.start_with: "application/json"
        - matcher.include: "charset=utf-8"

      X-Request-ID:
        matcher.and:
        - "{{ kind_of.string }}"
        - /^[0-9a-f-]{36}$/i  # UUID format
```

## Related Documentation

- [Step Reference](Step-Reference) -- Complete expression syntax
- [Writing Tests](Writing-Tests) -- Blueprint structure and validation concepts
