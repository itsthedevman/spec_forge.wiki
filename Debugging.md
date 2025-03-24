# Debugging Guide

This guide provides comprehensive information about debugging techniques in SpecForge to help you troubleshoot test failures and understand what's happening under the hood.

## Debug Flags

SpecForge provides several ways to trigger debugging:

```yaml
# At the spec level (applies to all expectations)
get_users:
  debug: true
  path: /users
  expectations:
  - expect:
      status: 200

# At the expectation level (just this expectation)
show_user:
  path: /users/{id}
  expectations:
  - expect:
      status: 200
  - debug: true
    expect:
      status: 404
```

You can use these aliases for `debug` if you prefer:
- `pry: true`
- `breakpoint: true`

## Configuring the Debug Handler

To use debugging effectively, you need to configure a debug handler in your `forge_helper.rb`:

```ruby
SpecForge.configure do |config|
  # Using Pry for interactive debugging
  config.on_debug { binding.pry }  # Requires 'pry' gem

  # Alternative: print debug information and continue
  config.on_debug { puts self.inspect }

  # Custom handler with selective logging
  config.on_debug do
    puts "URL: #{request.url}"
    puts "Expected status: #{expected_status}"
    puts "Actual status: #{response.status}"

    if response.status != expected_status
      binding.pry  # Only break on status mismatch
    end
  end
end
```

## The Debug Environment

When debugging is triggered, you're dropped into a rich environment with access to all aspects of the current test:

### Available Variables

**Test Structure**
- `forge` - The current Forge object being tested
- `spec` - The current Spec object
- `expectation` - Current Expectation object being run
- `example_group` - Current RSpec example group (the describe block)
- `example` - Current RSpec example (the it block)

**HTTP Details**
- `http_client` - The HTTP client instance
- `request` - Complete request object with all details
- `request_data` - Raw request configuration from YAML
- `response` - Complete response object with status, headers, and body

**Test Expectations**
- `expected_status` - Expected HTTP status code
- `expected_json` - Expected JSON structure
- `match_status` - RSpec matcher used to test status
- `match_json` - RSpec matcher used to test response body

**Context Management**
- `variables` - Current variables in scope
- `global` - Global context shared across tests
- `store` - Stored data from previous test runs

**Convenience Methods**
- `self` - Calling this returns a pretty-printed JSON overview of the context
- `to_h` - Returns a hash representation of the debug context
- `inspect` - Returns a formatted string representation of the context

## Common Debugging Scenarios

### 1. Unexpected Status Code

```ruby
# In your debug session
puts "Expected: #{expected_status}, Got: #{response.status}"
puts response.body.inspect  # Check for error messages
```

### 2. JSON Response Mismatch

```ruby
# In your debug session
puts "Expected JSON:"
puts expected_json.inspect
puts "\nActual JSON:"
puts response.body.inspect
```

### 3. Variable Resolution Issues

```ruby
# In your debug session
puts "Available variables:"
puts variables.inspect
puts "\nGlobal variables:"
puts global.inspect
```

### 4. Request Formation Problems

```ruby
# In your debug session
puts "Request URL: #{request.url}"
puts "Request body: #{request.body.resolved.inspect}"
puts "Request headers: #{request.headers.resolved.inspect}"
```

### 5. Store Access Issues

```ruby
# In your debug session
puts "Available stored data:"
puts store.inspect
```

## Advanced Debugging Techniques

### Inspecting Matchers

Matchers can be complex objects. To understand what a matcher is checking:

```ruby
puts match_json.description  # Shows human-readable matcher description
```

For compound matchers (like `matcher.and`):

```ruby
if match_json.respond_to?(:matchers)
  match_json.matchers.each_with_index do |matcher, index|
    puts "Matcher #{index + 1}: #{matcher.description}"
  end
end
```

### Tracing Variable Resolution

If a variable isn't resolving as expected, trace its resolution path:

```ruby
# For variable-related attributes
if expectation.respond_to?(:variables)
  variable_name = "user_id"  # Replace with your variable
  var = expectation.variables[variable_name]

  puts "Variable definition: #{var.inspect}"
  puts "Variable source: #{var.source}" if var.respond_to?(:source)
  puts "Variable value: #{var.resolved}"
end
```

### Testing Alternative Values

You can experiment with different values during debugging:

```ruby
# Try a manually constructed request
alt_request = HTTP::Request.new(
  base_url: "https://api.example.com",
  url: "/users/123",
  http_verb: "GET",
  headers: {"Authorization" => "Bearer test-token"}
)

alt_response = http_client.call(alt_request)
puts alt_response.status
puts alt_response.body
```

## Debugging Examples

### Example 1: Status Code Mismatch

```yaml
# Test that's failing
show_user:
  path: /users/{id}
  query:
    id: 999
  debug: true
  expectations:
  - expect:
      status: 200
```

During debugging, you might discover:
```
Actual status: 404
Response body: {"error":"User not found"}
```

Solution: Update your test to expect a 404 status or use a valid user ID.

### Example 2: JSON Structure Mismatch

```yaml
# Test that's failing
get_users:
  path: /users
  debug: true
  expectations:
  - expect:
      status: 200
      json:
        users:
          matcher.all:
            name: kind_of.string
            email: /@/
```

During debugging, you might discover:
```
Response body: {"data":{"users":[{"name":"John","email":"john@example.com"}]}}
```

Solution: Update your test to match the actual nested structure:
```yaml
json:
  data:
    users:
      matcher.all:
        name: kind_of.string
        email: /@/
```

### Example 3: Variable Resolution Problem

```yaml
# Test that's failing
update_user:
  variables:
    user: factories.user
  path: /users/{id}
  method: PATCH
  query:
    id: variables.user.id
  body:
    name: "Updated Name"
  debug: true
  expectations:
  - expect:
      status: 200
```

During debugging, you might discover:
```
Error: Cannot invoke "id" on nil
```

Solution: The factory creation may have failed. Check for factory errors or ensure the factory is properly defined.

## Console Debugging vs. Interactive Debugging

SpecForge supports both console output and interactive debugging:

### Console Debugging
Good for quick checks without interrupting the test flow:

```ruby
SpecForge.configure do |config|
  config.on_debug do
    puts "REQUEST: #{request.url}"
    puts "RESPONSE: #{response.status}"
    puts "BODY: #{response.body.inspect}"
  end
end
```

### Interactive Debugging
Good for complex issues where you need to explore or try different things:

```ruby
SpecForge.configure do |config|
  config.on_debug { binding.pry }  # Requires 'pry' gem
  # Or
  config.on_debug { binding.irb }  # Uses standard IRB
end
```

## Debugging in CI Environments

For CI environments, you can set up special debugging:

```ruby
SpecForge.configure do |config|
  if ENV["CI"] == "true"
    # In CI, log detailed information instead of breaking
    config.on_debug do |context|
      detailed_log = {
        url: request.url,
        method: request.http_verb,
        headers: request.headers.resolved,
        body: request.body.resolved,
        response_status: response.status,
        response_body: response.body
      }

      # Save to a debug log file
      File.write("debug_log.json", JSON.pretty_generate(detailed_log))
    end
  else
    # In development, use interactive debugging
    config.on_debug { binding.pry }
  end
end
```

## Combining with RSpec Debugging

Since SpecForge uses RSpec under the hood, you can combine it with RSpec debugging techniques:

```ruby
# In your forge_helper.rb
RSpec.configure do |config|
  # Enable verbose RSpec output
  config.formatter = :documentation

  # Log each example as it runs
  config.before(:each) do |example|
    puts "Running: #{example.metadata[:full_description]}"
  end
end
```

Remember, the `debug` option is your window into SpecForge's internal operations. Combined with the right debug handler, it's a powerful tool for understanding why tests fail and how to fix them.
