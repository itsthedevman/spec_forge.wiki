This guide will help you quickly set up SpecForge and create your first API tests that generate OpenAPI documentation.

## Installation

Add this line to your application's Gemfile:

```ruby
gem "spec_forge"
```

And then execute:

```bash
bundle install
```

Or install it yourself as:

```bash
gem install spec_forge
```

## Initial Setup

Initialize the required directory structure:

```bash
spec_forge init
```

Or with bundle:
```bash
bundle exec spec_forge init
```

This creates the `spec_forge` directory containing:
- `factories/` - Where factory definitions live
- `specs/` - Where your test specifications go
- `forge_helper.rb` - The central configuration file

## Basic Configuration

Open the `forge_helper.rb` file and configure your base API settings:

```ruby
SpecForge.configure do |config|
  # Base URL for all requests
  config.base_url = "http://localhost:3000"

  # Default headers sent with every request
  config.headers = {
    "Content-Type" => "application/json",
    "Accept" => "application/json"
  }
end
```

## Forging Your First Test

Let's write a simple test that validates your API and can generate OpenAPI documentation. Create a new spec file:

```bash
spec_forge new spec users
```

This creates `spec_forge/specs/users.yml`. Edit it with a simple test:

```yaml
get_user:
  path: /users/1
  method: GET
  expectations:
  - expect:
      status: 200
      headers:
        Content-Type: "application/json"
      json:
        id: 1
        name: kind_of.string
        email: /@/
```

## Running Your Tests

First, let's run the test to make sure your API is working:

```bash
spec_forge run
```

You should see RSpec output showing your test results.

## Generating Documentation

Once your tests are passing, you can generate OpenAPI documentation:

```bash
spec_forge docs
```

This creates OpenAPI specification files based on your test structure.

## Viewing Documentation

To view your documentation in a web interface:

```bash
spec_forge serve
```

This will generate the OpenAPI specifications (if needed) and start a local documentation server. In your browser, navigate to `http://localhost:8080` where you'll see a professional Swagger UI interface showing your API endpoint with:
- Request/response examples
- Schema definitions
- Status codes
- Header requirements

## Understanding What Happened

SpecForge transformed your simple YAML test into:
- **A working test** that verifies your API behavior
- **OpenAPI specifications** that describe your API structure
- **Documentation** that you can share with your team
- **A foundation** that you can enhance with additional configuration

The generated OpenAPI specification captures the basic structure from your tests. You can customize and enhance it further using configuration files in the `spec_forge/openapi/config/` directory.

## Documentation Options

Customize your documentation experience:

```bash
# Use Redoc instead of Swagger UI
spec_forge serve --ui redoc

# Run on a different port
spec_forge serve --port 3001

# Force regeneration (ignore cache)
spec_forge docs --fresh
spec_forge serve --fresh

# Generate JSON format instead of YAML
spec_forge docs --format json
```

## Using Dynamic Data

SpecForge integrates with Faker and FactoryBot for generating realistic test data:

```yaml
create_user:
  path: /users
  method: POST
  variables:
    username: faker.internet.username
    user: factories.user
  body:
    name: variables.username
    email: faker.internet.email
    company_id: variables.user.company.id
  expectations:
  - expect:
      status: 201
      json:
        id: kind_of.integer
        name: variables.username
        email: faker.internet.email
```

When this test runs, it validates your API with realistic data and includes examples in the generated documentation.

## Traditional Testing

While documentation generation is a key feature, you can focus purely on testing when needed:

```bash
# Run tests only (no documentation generation)
spec_forge run

# Run specific tests
spec_forge run users
spec_forge run users:get_user
```

## Next Steps

Now that you have the basics working, explore these advanced features:

- [Configuration](Configuration) - Detailed configuration options including OpenAPI customization
- [Writing Tests](Writing-Tests) - Learn the complete test structure and capabilities
- [Running SpecForge](Running-SpecForge) - Master all the command-line options
- [Factory Support](Factory-Support) - Working with test data
- [Dynamic Features](Dynamic-Features) - Variables, transformations, and more
- [Context System](Context-System) - Share state between tests using global variables and the store system
- [Callbacks](Callbacks) - Hook into the test lifecycle with custom Ruby code

## Advanced Features

SpecForge includes powerful features for building comprehensive test suites:

- **Context System** - Manage test state with global variables and a store system for sharing data between tests
- **Callbacks** - Run custom code at specific points in the test lifecycle
- **Compound Matchers** - Combine multiple validations with `matcher.and` for precise API contracts
- **Header Testing** - Validate response headers with specialized matchers
- **Advanced Matching** - Validate response structure with specialized matchers like `have_size`

These advanced features let you test complex API behaviors while maintaining the clean, declarative YAML syntax that makes SpecForge approachable.
