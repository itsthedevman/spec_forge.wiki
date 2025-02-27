# RSpec Matchers

SpecForge leverages RSpec's powerful matchers to validate responses. These matchers provide flexibility in testing while maintaining readability.

## Basic Matchers

The simplest form of matching is exact matching:

```yaml
expect:
  json:
    id: 1
    name: "John Doe"
    active: true
```

## Regular Expression Matching

For string values, you can use regular expressions directly:

```yaml
expect:
  json:
    email: /@/                    # Matches any string containing @
    slug: /^[a-z0-9-]+$/          # Matches slugs with lowercase letters, numbers, and hyphens
    description: /hello world/i   # Case-insensitive match using 'i' flag
    text_block: /^hello\s+\w+/m   # Multi-line match using 'm' flag
    mixed: /complex pattern/imx   # Multiple flags: case-insensitive, multi-line, extended mode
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
    email: be.present

    # Comparisons
    price:
      be.greater_than: 18
    stock:
      be.less_than_or_equal: 100
    rating:
      be.between:
      - 1
      - 5

    # Dynamic predicate methods
    published: be.published
    admin: be.admin
```

## "kind_of" Namespace

The `kind_of` namespace validates the type of values:

```yaml
expect:
  json:
    id: kind_of.integer
    name: kind_of.string
    metadata: kind_of.hash
    scores: kind_of.array
```

## "matcher" Namespace

The `matcher` namespace provides access to more advanced RSpec matchers:

```yaml
expect:
  json:
    tags:
      matcher.include:
      - featured
      - published

    config:
      matcher.have_key: api_version

    items:
      matcher.have_attributes:
        size: 3
        empty: false
```

For strict hash matching:

```yaml
json:
  user:
    matcher.match:
      id: 1
      name: "John"
      role: "admin"
    # This will fail if the response contains any additional keys
```

## Combined Matchers

You can combine matchers for complex validations:

```yaml
expect:
  json:
    # All items in the array should be strings
    tags:
      matcher.all:
        kind_of.string

    # All items should match a pattern
    codes:
      matcher.all: /^[A-Z]{3}\d{3}$/

    # Match a specific structure with type checking
    user:
      id: kind_of.integer
      roles:
        matcher.include:
        - admin
      settings:
        notifications:
          email: be.true
          push: be.false
```

## Custom Matchers

If you have custom RSpec matchers registered, you can use them in SpecForge:

```yaml
expect:
  json:
    date: be.valid_date
    phone: be.valid_phone_number
```

These matchers must be registered in your test environment for SpecForge to use them.
