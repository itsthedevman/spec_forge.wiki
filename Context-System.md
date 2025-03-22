# Context System

SpecForge's context system provides a powerful way to share state between tests and manage test data. It consists of three main components:

1. **Global Variables** - File-level shared variables accessible across all specs
2. **Variables System** - Spec and expectation level variables with precedence rules
3. **Store** - A mechanism for saving and retrieving test results between expectations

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
      status: variables.status_code  # Uses spec-level value (201)
      json:
        username: variables.username

  - variables:
      # Expectation-level variables that override spec-level
      status_code: 422  # Takes precedence over spec-level value
      username: ""      # Takes precedence over spec-level value
    expect:
      status: variables.status_code  # Will be 422 from expectation-level
```

In this example:
- `base_url` is available to all specs as a global variable
- `username` and `status_code` are defined at the spec level for all expectations
- The second expectation defines its own `status_code` and `username`, which take precedence for that specific expectation only
- The first expectation still uses the original spec-level values

## The Store System

The store system allows you to save test data and reference it in subsequent tests. It captures the complete test state, including requests, responses, and variables. This is incredibly useful for:

- Testing workflows that span multiple requests
- Using IDs or tokens from previous responses
- Validating that data from one endpoint matches data from another

### Storing Test Data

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

### Accessing Stored Data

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

### Store Scopes

SpecForge supports two store scopes:

1. **File scope** (default): Stored data is available throughout the entire file
   ```yaml
   store_as: new_user  # Available to all specs in the file
   ```

2. **Spec scope**: Stored data is only available within the current spec
   ```yaml
   store_as: spec.temp_data  # Only available within this spec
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

## Practical Example: Authentication Flow

Here's a complete example showing how the context system works in a typical authentication flow:

```yaml
global:
  variables:
    credentials:
      email: "user@example.com"
      password: "password123"

# Login and get token
login:
  path: "/auth/login"
  method: post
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
  expectations:
  - expect:
      status: 200
      json:
        email: global.variables.credentials.email

# Logout and verify token is invalidated
logout:
  path: "/auth/logout"
  method: post
  headers:
    Authorization:
      transform.join:
      - "Bearer "
      - store.auth.body.token
  store_as: logout_result
  expectations:
  - expect:
      status: 200

# Verify the token no longer works
verify_token_invalid:
  path: "/profile"
  headers:
    Authorization:
      transform.join:
      - "Bearer "
      - store.auth.body.token
  expectations:
  - expect:
      status: 401
```

This example demonstrates all three components of the context system working together:
1. Global variables for credentials
2. Variable overlay for different expectations
3. Store functionality to capture and reuse tokens

## Using the Context System with Callbacks

The context system is also accessible in callbacks, which we'll cover in more detail in the [Callbacks](Callbacks) documentation. Here's a quick example:

```ruby
SpecForge.configure do |config|
  config.define_callback :after_login do |context|
    # Access stored data in the callback
    token = SpecForge.context.store["auth"].body["token"]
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
