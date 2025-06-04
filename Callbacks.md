SpecForge's callback system lets you hook into the test lifecycle to run custom code at specific points during test execution. This enables powerful integrations with your application and test environment.

## Introduction

Callbacks are custom Ruby blocks that you register with SpecForge and then reference in your YAML specs. They allow you to:

- Set up test prerequisites (database state, fixtures, etc.)
- Clean up after tests complete
- Log test progress and results
- Store custom configuration and test data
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

### Custom Test Data and Configuration

```ruby
SpecForge.configure do |config|
  config.register_callback(:setup_test_environment) do |context|
    # Store test configuration that your tests can reference
    SpecForge.context.store.set(
      "app_config",
      api_version: "v2.1",
      base_url: "https://staging-api.example.com",
      timeout_seconds: 30,
      feature_flags: {
        advanced_search: true,
        beta_ui: context.file_name.include?("beta"),  # Conditional features!
        admin_panel: context.file_name == "admin_tests"
      }
    )

    # Store test metadata and computed values
    SpecForge.context.store.set(
      "test_metadata",
      suite_id: SecureRandom.uuid,
      started_at: Time.current,
      environment: ENV.fetch("TEST_ENV", "local"),
      git_commit: `git rev-parse HEAD`.strip
    )

    # Store test user IDs (perhaps from seeded data)
    SpecForge.context.store.set(
      "test_users",
      admin_id: find_or_create_admin_user.id,
      regular_id: find_or_create_regular_user.id
    )
  end

  private

  def find_or_create_admin_user
    User.find_or_create_by(email: "admin@test.example") do |user|
      user.name = "Test Admin"
      user.role = "admin"
    end
  end

  def find_or_create_regular_user
    User.find_or_create_by(email: "user@test.example") do |user|
      user.name = "Test User"
      user.role = "user"
    end
  end
end
```

Then in your YAML tests, you can reference this custom data:

```yaml
global:
  callbacks:
  - before_file: setup_test_environment

get_user_profile:
  path: "/users/{id}"
  query:
    id: store.test_users.admin_id
  headers:
    X-API-Version: store.app_config.api_version
    X-Suite-ID: store.test_metadata.suite_id
  expectations:
  - expect:
      status: 200

test_admin_features:
  path: "/admin/dashboard"
  query:
    beta_features: store.app_config.feature_flags.admin_panel
  expectations:
  - name: "Admin dashboard loads with correct features"
    expect:
      status: 200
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
- **Store scope wisely**: Use file scope for data needed across specs, spec scope for temporary data

## Advanced: Accessing the Store in Callbacks

The store system is fully accessible within callbacks, making it perfect for setting up shared test data:

```ruby
SpecForge.configure do |config|
  config.register_callback(:after_auth_success) do |context|
    # Only run this logic after successful login
    if context.expectation_name.include?("login") && context.response.status == 200
      token = context.response.body["token"]
      user_id = context.response.body["user"]["id"]

      # Store authentication data for subsequent tests
      SpecForge.context.store.set(
        "current_session",
        scope: :file,  # Available to all specs in this file
        auth_token: token,
        user_id: user_id,
        logged_in_at: Time.current
      )

      puts "Stored session data for user #{user_id}"
    end
  end
end
```

This approach lets you build sophisticated test flows that maintain and share state between requests without needing explicit `store_as` directives in every YAML spec.
