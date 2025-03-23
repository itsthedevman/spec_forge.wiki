# RSpec Matchers

SpecForge leverages RSpec's powerful matchers to validate responses, making it easy to write flexible yet precise tests.

## Basic Matchers

The simplest form of matching is exact value comparison:

```yaml
expect:
  json:
    id: 1
    name: "John Doe"
    active: true
```

## Regular Expression Matching

Match string values using regular expressions:

```yaml
expect:
  json:
    email: /@/                    # Matches any string containing @
    slug: /^[a-z0-9-]+$/          # Matches specific pattern
    description: /hello world/i   # Case-insensitive with 'i' flag
```

## "be" Namespace

The `be` namespace provides access to RSpec's predicate matchers:

```yaml
expect:
  json:
    # Simple predicates
    active: be.true
    deleted: be.false
    description: be.nil
    tags: be.empty

    # Comparisons
    price:
      be.greater_than: 18
    stock:
      be.less_than_or_equal: 100
    rating:
      be.between:
      - 1
      - 5
```

## "kind_of" Namespace

Validate the type of values:

```yaml
expect:
  json:
    id: kind_of.integer
    name: kind_of.string
    metadata: kind_of.hash
    scores: kind_of.array
```

## "matcher" Namespace

Access more advanced RSpec matchers:

```yaml
expect:
  json:
    # Collection content
    tags:
      matcher.include: "featured"

    # Hash keys
    config:
      matcher.have_key: "version"

    # Size checking
    items:
      matcher.have_size: 5

    # Compound matching
    email:
      matcher.and:
      - kind_of.string
      - /@/
```

For more details on advanced matchers like `matcher.and`, `have_size`, and matching behavior details, see [Advanced Matchers](Advanced-Matchers).

## Common Testing Patterns

Here are some common patterns for testing different API responses:

```yaml
# User object validation
user:
  id: kind_of.integer
  name: kind_of.string
  email: /@/
  roles:
    matcher.include: "user"

# Error response validation
error:
  code: "invalid_input"
  message: kind_of.string

# Collection validation
items:
  matcher.have_size:
    be.greater_than: 0
```
