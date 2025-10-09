SpecForge's context system provides a powerful way to share state between tests and manage test data. It consists of three main components:

1. **Global Variables** - File-level shared variables accessible across all specs
2. **Variables System** - Spec and expectation level variables with precedence rules
3. **Store** - A flexible mechanism for saving and retrieving test results and custom data between expectations

## Global Variables

Global variables let you define values at the file level that are accessible across all specs in that file. These variables are executed and memoized once at the start of the file execution, making them ideal for shared configuration, common test data, and other values that multiple specs need.

```yaml
# Define global variables at the file level
global:
  variables:
    api_version: "v2"
    environment: "test"
    admin_credentials:
      email: "admin@example.com"
      password: "adminpass123"

# Use global variables in any spec in the file
get_users:
  path: "/api/{version}/users"
  query:
    version: global.variables.api_version
  expectations:
    - expect:
        status: 200
        json:
          environment: global.variables.environment
```

Global variables are useful for:

- API versions and environment settings
- Shared credentials
- Common test data
- Base URLs and paths

## Variables System

The variables system in SpecForge manages test data at different levels, with specific precedence rules:

1. Spec-level variables (base level)
2. Expectation-level variables (higher precedence)

When a variable exists at both levels, the expectation-level value takes precedence - this allows you to define common variables at the spec level while overriding specific ones for particular test cases:

> **Note**: Global variables operate independently from the spec/expectation variable system. They cannot be overridden by spec or expectation variables, and follow their own separate rules.

> **Important timing detail**: Variables defined at the spec level are run and memoized once before running all the expectations for that spec. Variables defined at the expectation level are run and memoized just before that specific test runs. This means spec-level values remain consistent across all expectations within a spec.

```yaml
global:
  variables:
    base_url: "https://api.example.com"

create_user:
  variables:
    # Spec-level variables
    username: faker.internet.username
    status_code: 201
  expectations:
    - expect:
        status: variables.status_code # Uses spec-level value (201)
        json:
          username: variables.username

    - variables:
        # Expectation-level variables that override spec-level
        status_code: 422 # Takes precedence over spec-level value
        username: "" # Takes precedence over spec-level value
      expect:
        status: variables.status_code # Will be 422 from expectation-level
```

In this example:

- `base_url` is available to all specs as a global variable
- `username` and `status_code` are defined at the spec level for all expectations
- The second expectation defines its own `status_code` and `username`, which take precedence for that specific expectation only
- The first expectation still uses the original spec-level values

## The Store System

The store system allows you to save test data and reference it in subsequent tests. It captures test state including requests, responses, variables, and custom data. This is incredibly useful for:

- Testing workflows that span multiple requests
- Using IDs or tokens from previous responses
- Storing custom configuration and metadata
- Validating that data from one endpoint matches data from another

### Storing API Response Data

Use the `store_as` directive to save a response:

```yaml
create_user:
  path: "/users"
  method: post
  body:
    name: "John Doe"
    email: "john@example.com"
  # This stores the entire response (status, headers, body)
  store_as: new_user
  expectations:
    - expect:
        status: 201
```

### Accessing Stored Response Data

Reference stored data using the `store.` prefix:

```yaml
get_user:
  path: "/users/{id}"
  query:
    # Use the ID from the previously stored response
    id: store.new_user.body.id
  expectations:
    - expect:
        status: 200
        json:
          # Verify that the name matches what we created
          name: store.new_user.body.name
          email: store.new_user.body.email
```

### Storing Custom Data via Callbacks

Beyond API responses, you can store custom configuration, test metadata, or any other data you need via callbacks. The store system now uses OpenStruct for maximum flexibility, allowing you to store any structure you want:

```ruby
# In your forge_helper.rb
SpecForge.configure do |config|
  config.register_callback(:setup_test_config) do |context|
    # Store custom configuration data
    SpecForge.context.store.set(
      "test_config",
      api_version: "v2.1",
      environment: "staging",
      feature_flags: {
        advanced_search: true,
        beta_ui: false
      }
    )

    # Store test metadata
    SpecForge.context.store.set(
      "test_metadata",
      suite_id: SecureRandom.uuid,
      started_at: Time.current,
      test_users: {
        admin_id: 1001,
        regular_id: 1002
      }
    )

    # Store computed values or external API results
    SpecForge.context.store.set(
      "external_data",
      weather_api_key: ENV['WEATHER_API_KEY'],
      timezone_offset: Time.zone.utc_offset / 3600,
      build_info: {
        commit: `git rev-parse HEAD`.strip,
        branch: `git branch --show-current`.strip
      }
    )
  end
end
```

Then reference this custom data in your tests:

```yaml
global:
  callbacks:
    - before_file: setup_test_config

get_search_results:
  path: "/search"
  headers:
    X-API-Version: store.test_config.api_version
    X-Suite-ID: store.test_metadata.suite_id
  query:
    advanced: store.test_config.feature_flags.advanced_search
  expectations:
    - expect:
        status: 200
```

### Store Scopes

SpecForge supports two store scopes:

1. **File scope** (default): Stored data is available throughout the entire file

   ```yaml
   store_as: new_user # Available to all specs in the file
   ```

2. **Spec scope**: Stored data is only available within the current spec
   ```yaml
   store_as: spec.temp_data # Only available within this spec
   ```

Custom data stored via callbacks also supports scoping:

```ruby
# File scope (default)
SpecForge.context.store.set("global_config", api_version: "v2")

# Spec scope (cleared between specs)
SpecForge.context.store.set("temp_data", scope: :spec, session_id: "abc123")
```

Spec-scoped data is automatically cleared between specs to prevent unintended data leakage.

### What Gets Stored

When you use `store_as`, the following data is saved:

- **Request information**:

  - `store.id.request.url` - The full URL
  - `store.id.request.http_verb` - The HTTP method
  - `store.id.request.headers` - Request headers
  - `store.id.request.body` - Request body

- **Response information**:

  - `store.id.status` - The HTTP status code
  - `store.id.headers` - Response headers
  - `store.id.body` - Parsed response body

- **Test context**:
  - `store.id.variables` - Variables available during the test

For custom data, you can store any structure you need - the store will accept any data and make it accessible via dot notation.

## Practical Example: Authentication Flow with Custom Configuration

Here's a complete example showing how the context system works in a typical authentication flow with custom configuration:

```yaml
global:
  variables:
    credentials:
      email: "user@example.com"
      password: "password123"
  callbacks:
    - before_file: setup_test_environment

# Login and get token
login:
  path: "/auth/login"
  method: post
  headers:
    X-API-Version: store.app_config.api_version
    X-Environment: store.app_config.environment
  body: global.variables.credentials
  store_as: auth
  expectations:
    - expect:
        status: 200
        json:
          token: kind_of.string
          user:
            email: global.variables.credentials.email

# Use the token to access a protected resource
get_profile:
  path: "/profile"
  headers:
    Authorization:
      transform.join:
        - "Bearer "
        - store.auth.body.token
    X-API-Version: store.app_config.api_version
  expectations:
    - expect:
        status: 200
        json:
          email: global.variables.credentials.email

# Verify feature flags affect behavior
test_features:
  path: "/dashboard"
  headers:
    Authorization:
      transform.join:
        - "Bearer "
        - store.auth.body.token
  query:
    beta_features: store.app_config.feature_flags.beta_dashboard
    user_id: store.test_metadata.test_users.admin_id
  expectations:
    - expect:
        status: 200
```

With the corresponding callback:

```ruby
SpecForge.configure do |config|
  config.register_callback(:setup_test_environment) do |context|
    SpecForge.context.store.set(
      "app_config",
      api_version: "v2.1",
      environment: "test",
      feature_flags: {
        beta_dashboard: true,
        advanced_search: false
      }
    )

    SpecForge.context.store.set(
      "test_metadata",
      test_users: {
        admin_id: 1001,
        regular_id: 1002
      },
      test_run_info: {
        started_at: Time.current,
        suite_id: SecureRandom.uuid
      }
    )
  end
end
```

This example demonstrates all three components of the context system working together:

1. Global variables for credentials
2. Variable precedence for different expectations
3. Store functionality to capture API responses AND custom configuration

> **💡 Pro tip**: The store system is incredibly flexible! You can store complex nested data structures, computed values, or even the results of external API calls. Some advanced use cases include storing database IDs from test fixtures, caching expensive computations between tests, or maintaining state for multi-step workflows that span dozens of requests. The store accepts any data structure - from simple strings to deeply nested hashes with arrays and custom objects!

## Using the Context System with Callbacks

The context system is also accessible in callbacks, which we'll cover in more detail in the [Callbacks](Callbacks) documentation. Here's a quick example:

```ruby
SpecForge.configure do |config|
  config.define_callback :after_login do |context|
    # Access stored data in the callback
    token = SpecForge.context.store["auth"].body["token"]

    # Store additional computed data
    SpecForge.context.store.set(
      "session_info",
      token_expires_at: 1.hour.from_now,
      user_permissions: ["read", "write"],
      calculated_metrics: {
        login_duration: Time.current - context.started_at,
        request_count: context.request_count || 0
      }
    )

    puts "Successfully logged in with token: #{token}"
  end
end
```

Then reference this callback in your YAML:

```yaml
global:
  callbacks:
    - after_each: after_login
```
