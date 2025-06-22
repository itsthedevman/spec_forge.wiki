SpecForge provides powerful matcher capabilities beyond basic equality checks. These advanced matchers allow for more flexible and precise testing of API responses.

## Compound Matchers

The `matcher.and` feature allows you to combine multiple matchers, requiring all conditions to be satisfied:

```yaml
expect:
  json:
    email:
      matcher.and:
      - kind_of.string
      - /@/
      - matcher.end_with: ".com"
```

This verifies that the email is a string, contains "@", and ends with ".com".

Compound matchers are particularly useful for:

1. **Type + Value Validation** - Ensuring a field is both the right type and has the right value
2. **Range Checking** - Verifying a value falls within a specific range
3. **Complex String Validation** - Combining regex and string operations for thorough text validation
4. **Header Validation** - Testing complex header requirements

### Real-World Examples

```yaml
# Combining type checking with exact equality
name:
  matcher.and:
  - kind_of.string
  - "John Doe"

# Combining type checking with range checking
age:
  matcher.and:
  - kind_of.integer
  - be.greater_than: 18
  - be.less_than: 65

# Combining multiple string validations
slug:
  matcher.and:
  - kind_of.string
  - /^[a-z0-9-]+$/
  - be.present
```

## Header Testing with Compound Matchers

Headers often have complex requirements that benefit from compound matching:

```yaml
expect:
  status: 200
  headers:
    # API versioning with format validation
    X-API-Version:
      matcher.and:
      - kind_of.string
      - /^v\d+\.\d+$/
      - matcher.start_with: "v2"

    # Cache control with multiple directives
    Cache-Control:
      matcher.and:
      - matcher.include: "max-age="
      - matcher.include: "private"
      - matcher.include: "no-transform"

    # Content type with charset validation
    Content-Type:
      matcher.and:
      - matcher.start_with: "application/json"
      - matcher.include: "charset=utf-8"

    # Request tracking with UUID format
    X-Request-ID:
      matcher.and:
      - kind_of.string
      - /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i

    # Security headers with specific values
    X-Frame-Options:
      matcher.and:
      - kind_of.string
      - matcher.match: /^(DENY|SAMEORIGIN|ALLOW-FROM .+)$/

    # CORS headers with multiple origins
    Access-Control-Allow-Origin:
      matcher.and:
      - kind_of.string
      - matcher.match: /^(https:\/\/[a-z0-9.-]+|http:\/\/localhost:\d+|\*)$/

    # Rate limiting headers
    X-RateLimit-Remaining:
      matcher.and:
      - kind_of.string
      - /^\d+$/
      - be.present
```

## Size Matcher

The `have_size` matcher provides a clean way to verify the size of collections:

```yaml
expect:
  json:
    items:
      matcher.have_size: 5
```

This checks that the `items` array or collection has exactly 5 elements.

The matcher works with:
- Arrays
- Hashes
- Strings
- Any object that responds to `size` or `length`

You can also combine it with other matchers for more flexible size checking:

```yaml
users:
  matcher.have_size:
    be.greater_than: 10
```

## Array and Hash Matching Behavior

SpecForge uses different default matching behaviors for arrays and hashes:

### Hash Matching Behavior

SpecForge implements a special matching approach for better error messages:

1. **Top-level keys**: Each key in the top-level response is checked individually
2. **Nested hashes**: Deeper nested hashes use the standard `include` matcher
3. **Empty hashes**: Empty hash expectations (`{}`) use direct equality comparison

```yaml
expect:
  json:
    # Top-level keys checked individually for better errors
    id: 1
    user:
      # Nested hash uses standard include matcher
      name: "John"
      role: "admin"
```

This approach gives you much more specific error messages for top-level failures. Instead of a generic "hash doesn't include expected values" message, you'll see exactly which key had the wrong value.

For nested hashes, the traditional `include` matcher behavior is still used, providing flexibility but potentially less specific error messages.

### Array Matching Behavior

For arrays, SpecForge uses the `contain_exactly` matcher for non-empty arrays, requiring an exact match of the elements:

```yaml
expect:
  json:
    tags:
    - "featured"
    - "new"
```

This test will only pass if the array contains exactly these two elements, no more and no less.

For empty arrays, SpecForge uses direct equality comparison:

```yaml
expect:
  json:
    tags: [] # Uses eq([]) internally
```

This approach provides clearer error messages for both cases.

### Changing Default Behavior

If you need strict hash matching, use the explicit `matcher.match` operator:

```yaml
user:
  matcher.match:
    id: 1
    name: "John"
  # This will fail if the response contains any additional keys
```

For flexible array matching, use `matcher.include` explicitly:

```yaml
tags:
  matcher.include:
  - "featured"
  # This will pass as long as "featured" is in the array, regardless of other elements
```

## Combining Advanced Matchers

The real power comes from combining these advanced matchers:

```yaml
expect:
  status: 200
  headers:
    X-Response-Time:
      matcher.and:
      - kind_of.string
      - /^\d+ms$/
      - be.present
  json:
    # Complex array validation
    users:
      matcher.and:
      - matcher.have_size:
          be.greater_than: 0
      - matcher.all:
          matcher.include:
            name: kind_of.string
            email: /@/

    # API metadata with compound validation
    metadata:
      version:
        matcher.and:
        - kind_of.string
        - /^v\d+\.\d+\.\d+$/
      timestamp:
        matcher.and:
        - kind_of.string
        - /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$/
```

This checks that:
1. The response time header is a string, matches the "Xms" format, and is present
2. The `users` array has at least one element
3. Every element in the array is a hash that includes `name` (a string) and `email` (containing @)
4. The API metadata has properly formatted version and timestamp fields

These advanced matchers give you the precision to validate complex API contracts while maintaining readable, declarative test specifications.
