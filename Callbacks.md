# Callbacks

SpecForge's callback system lets you hook into the test lifecycle to run custom code at specific points during test execution. This enables powerful integrations with your application and test environment.

## Introduction

Callbacks are custom Ruby blocks that you register with SpecForge and then reference in your YAML specs. They allow you to:

- Set up test prerequisites (database state, fixtures, etc.)
- Clean up after tests complete
- Log test progress and results
- Or whatever your heart desires

## Registering Callbacks

Callbacks are registered in your `forge_helper.rb` file using any of these equivalent methods:

```ruby
# These all do the same thing
SpecForge.configure do |config|
  config.register_callback(:callback_name) do |context|
    # Your callback code
  end

  # Aliases for the same functionality
  config.define_callback(:another_callback) { |context| puts "Running callback" }
  config.callback(:yet_another) { |context| puts "Also a callback" }
end

# You can also register callbacks directly
SpecForge.register_callback(:global_callback) do |context|
  puts "Callback party"
end
```

Each callback receives a context object containing state information relevant to the current execution point.

## Lifecycle Hooks

Callbacks can be registered for these specific points in the test lifecycle:

| Hook | When It Runs | Context Data Available |
|------|--------------|------------------------|
| `before_file` | Before running any specs in a file | File metadata |
| `after_file` | After all specs in a file complete | File metadata |
| `before_spec` | Before running each spec | File + spec metadata |
| `after_spec` | After a spec completes | File + spec metadata |
| `before_each` or just `before` | Before running each expectation | All context data |
| `after_each` or just `after` | After each expectation completes | All context data including results |

## Using Callbacks in YAML

Reference callbacks in your YAML specs at the global level:

```yaml
global:
  callbacks:
  # File-level callbacks
  - before_file: setup_database
    after_file: cleanup_database

  # Expectation-level callbacks
  - before_each: log_request
    after_each: log_response

  # Shorthand syntax
  - before: prepare_test_data  # Same as before_each
    after: verify_result       # Same as after_each
```

## Context Data

Each callback receives a context object with data appropriate to its scope. The available properties depend on which lifecycle hook is running:

### File Context (`before_file`/`after_file`)
- `file_name` - Base name of the current file
- `file_path` - Absolute path to the current file
- `forge` - The current Forge object

### Spec Context (`before_spec`/`after_spec`)
*Includes all File Context plus:*
- `spec` - The current Spec object
- `spec_name` - Name of the current spec
- `variables` - Variables defined for this spec

### Expectation Context (`before_each`/`after_each`)
*Includes all Spec Context plus:*
- `expectation` - The current Expectation object
- `expectation_name` - Name of the current expectation
- `request` - HTTP request details (in `before_each` and `after_each`)
- `response` - HTTP response (only in `after_each`)
- `example_group` - The RSpec example group
- `example` - The RSpec example

### Additional Context Fields
*Added to all contexts:*
- `callback_type` - The type of callback (e.g., "before_file")
- `callback_timing` - The timing portion (e.g., "before")
- `callback_scope` - The scope portion (e.g., "file")

## Example Use Cases

### Database Setup and Cleanup

```ruby
SpecForge.configure do |config|
  config.register_callback(:prepare_database) do |context|
    # Clean database before each test
    DatabaseCleaner.strategy = :transaction
    DatabaseCleaner.start
  end

  config.register_callback(:cleanup_database) do |context|
    # Clean up after each test
    DatabaseCleaner.clean
  end
end
```

### Logging and Monitoring

```ruby
SpecForge.configure do |config|
  config.register_callback(:log_test_start) do |context|
    puts "Running: #{context.spec_name} - #{context.expectation_name}"
  end

  config.register_callback(:log_test_result) do |context|
    status = context.response.status
    symbol = status < 400 ? "✓" : "✗"
    puts "#{symbol} Result: #{status} for #{context.expectation_name}"
  end
end
```

### Custom Authentication

```ruby
SpecForge.configure do |config|
  config.register_callback(:handle_auth) do |context|
    # Check if we need to authenticate this request
    if context.request.headers["Authorization"].blank?
      # Get a token from our auth service
      token = AuthService.get_token
      context.request.headers["Authorization"] = "Bearer #{token}"
    end
  end
end
```

### Generating Test Data

```ruby
SpecForge.configure do |config|
  config.register_callback(:seed_test_data) do |context|
    # Create records needed for all tests in this file
    case context.file_name
    when "users"
      # Create some test users
      admin = FactoryBot.create(:user, role: "admin")
      guest = FactoryBot.create(:user, role: "guest")

      # Store IDs in global context for tests to use
      SpecForge.context.global.variables[:admin_id] = admin.id
      SpecForge.context.global.variables[:guest_id] = guest.id
    end
  end
end
```

## Practical Example: Complete Test Flow

Here's a complete example showing multiple callbacks working together:

```yaml
# In spec_forge/specs/users.yml
global:
  callbacks:
  - before_file: prepare_test_data
    after_file: cleanup_test_data
  - before: log_request
    after: log_response

# Tests follow...
```

```ruby
# In spec_forge/forge_helper.rb
SpecForge.configure do |config|
  # Test data preparation and cleanup
  config.register_callback(:prepare_test_data) do |context|
    puts "Setting up test data for #{context.file_name}"
    # Create required database records, etc.
  end

  config.register_callback(:cleanup_test_data) do |context|
    puts "Cleaning up after #{context.file_name} tests"
    # Clean up any created resources
  end

  # Request/response logging
  config.register_callback(:log_request) do |context|
    puts "#{context.request.http_verb} #{context.request.url}"
  end

  config.register_callback(:log_response) do |context|
    status = context.response.status
    symbol = (200..299).include?(status) ? "✓" : "✗"
    puts "#{symbol} #{status}: #{context.expectation_name}"
  end
end
```

## Best Practices

- **Keep callbacks focused**: Each callback should have a single responsibility
- **Use naming conventions**: Adopt a consistent naming scheme for callbacks
- **Handle errors gracefully**: Add error handling to prevent test failures due to callback errors
- **Use the appropriate scope**: Choose the right lifecycle hook based on when your code needs to run
- **Document your callbacks**: Add comments explaining what each callback does
- **Avoid side effects**: Be careful not to change state that affects other tests

<!-- ## Using Store with Callbacks

Callbacks can interact with SpecForge's store system to save data between tests:

```ruby
SpecForge.configure do |config|
  config.register_callback(:save_auth_token) do |context|
    # After a successful login
    if context.expectation_name.include?("login") && context.response.status == 200
      token = context.response.body["token"]

      # Store custom data directly in the store
      SpecForge.context.store.set("auth_token", {
        token: token,
        created_at: Time.now,
        user_id: context.response.body["user_id"]
      })
    end
  end
end
```

With this approach, you can implement complex test flows that maintain state between requests without needing to explicitly use `store_as` in your YAML specs. -->
