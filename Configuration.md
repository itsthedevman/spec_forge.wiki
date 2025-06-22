SpecForge offers flexible configuration options at multiple levels, allowing you to customize behavior globally or for specific tests.

## Basic Configuration

When you initialize SpecForge, it creates a `forge_helper.rb` file in your `spec_forge` directory. This serves as your central configuration file:

```ruby
SpecForge.configure do |config|
  # Base URL for all requests
  config.base_url = "http://localhost:3000"

  # Optional: Default headers sent with every request
  config.headers = {
    "Authorization" => "Bearer #{ENV.fetch("API_TOKEN", "")}",
    "Accept" => "application/json"
  }

  # Optional: Default query parameters for all requests
  config.query = {
    api_key: ENV["API_KEY"]
  }
end
```

## Framework Integration

SpecForge works seamlessly with Rails and RSpec:

```ruby
# Rails Integration
require_relative "../config/environment"

# RSpec Integration (includes your existing configurations)
require_relative "../spec/spec_helper"

# Load custom files (models, libraries, etc)
Dir[File.join(__dir__, "..", "lib", "**", "*.rb")].sort.each { |f| require f }
```

## Configuration Levels

All configuration options can be overridden at three levels (in order of precedence):

1. Individual expectation (highest priority)
2. Spec level
3. Global configuration (forge_helper.rb) (lowest priority)

Example of overriding at different levels:

```yaml
# Override at spec level
get_user:
  base_url: https://staging.example.com
  headers:
    x_custom_header: "overridden" # Underscore keys automatically convert to "X-Custom-Header"

  expectations:
  # Override for a specific expectation
  - base_url: https://prod.example.com
    headers:
      X-Custom-Header: "expectation-specific" # HTTP-style headers used as-is
    expect:
      status: 200
```

## Factory Configuration

SpecForge provides flexible configuration options for working with FactoryBot factories:

```ruby
SpecForge.configure do |config|
  # Disable auto-discovery if needed (default: true)
  config.factories.auto_discover = false

  # Add custom factory paths (appends to default paths)
  config.factories.paths += ["lib/factories"]
end
```

## Callback Registration

Configure callbacks for the test lifecycle:

```ruby
SpecForge.configure do |config|
  # Register a callback for database setup
  config.register_callback(:prepare_database) do |context|
    DatabaseCleaner.strategy = :transaction
    DatabaseCleaner.start
  end

  # Register a callback for database cleanup
  config.register_callback(:cleanup_database) do |context|
    DatabaseCleaner.clean
  end

  # These are all equivalent
  config.define_callback(:log_request) { |context| puts "REQUEST: #{context.request.url}" }
  config.callback(:log_response) { |context| puts "RESPONSE: #{context.response.status}" }
end

# You can also register callbacks directly on the module
SpecForge.register_callback(:global_callback) do |context|
  # Your callback code here
end
```

For more details, see the [Callbacks](Callbacks) documentation.

## Debug Configuration

SpecForge provides flexible debugging capabilities that can be configured in your `forge_helper.rb`:

```ruby
SpecForge.configure do |config|
  # Custom debug handler (defaults to printing state overview)
  config.on_debug { binding.pry }  # Requires 'pry' gem

  # Alternatively, use a more complex debug handler
  config.on_debug do
    puts "Request URL: #{request.url}"
    puts "Response status: #{response.status}"

    if response.status >= 400
      # Only start interactive debugging for error responses
      binding.pry
    end
  end
end
```

For comprehensive information about debugging capabilities, available variables, and common debugging scenarios, see the [Debugging Guide](Debugging).

## Test Framework Configuration

Access RSpec's configuration through the `rspec` (aliased `specs`) attribute:

```ruby
SpecForge.configure do |config|
  # Setup before all tests
  config.rspec.before(:suite) do
    DatabaseCleaner.strategy = :truncation
    DatabaseCleaner.clean_with(:truncation)
  end

  # Wrap each test
  config.rspec.around do |example|
    DatabaseCleaner.cleaning do
      example.run
    end
  end
end
```

## Working with Multiple Environments

Configure different settings for different environments:

```ruby
SpecForge.configure do |config|
  config.base_url = ENV.fetch("API_BASE_URL", "http://localhost:3000")

  config.headers = {
    "Authorization" => "Bearer #{ENV["API_TOKEN"]}",
    "Accept" => "application/json"
  }
end
```

Then run with different environment variables:

```bash
# Local development
spec_forge serve

# Staging environment
API_BASE_URL=https://staging-api.example.com spec_forge docs

# Production documentation
API_BASE_URL=https://api.example.com API_TOKEN=prod-token spec_forge docs --format json
```

## Documentation Generation

For information about customizing your generated OpenAPI documentation, see the [Documentation Generation](Documentation-Generation) guide.
