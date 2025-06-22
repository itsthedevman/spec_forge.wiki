SpecForge provides several commands for different workflows, from generating documentation to running tests to managing your project structure.

## Available Commands

When you run `spec_forge` without any arguments, you'll see the available commands and their descriptions.

## Documentation Commands

### Generate Documentation

Create OpenAPI specifications from your test results:

```bash
spec_forge docs                    # Smart caching (default)
spec_forge docs --fresh            # Re-run tests, ignore cache
spec_forge docs --format json      # Generate JSON format instead of YAML
spec_forge docs --output ./api.yml # Custom output file path
```

### Serve Documentation

Generate documentation and start a local web server:

```bash
spec_forge serve                   # Generate if needed + serve (default)
spec_forge serve --fresh           # Re-run tests + serve
spec_forge serve --ui redoc        # Use Redoc interface instead of Swagger UI
spec_forge serve --port 3001       # Custom port (default: 8080)
spec_forge serve --format json     # Generate in JSON format
```

The serve command automatically opens your browser to view the documentation.

## Testing Commands

### Run All Tests

Execute your test suite without generating documentation:

```bash
spec_forge run
```

Since documentation generation is now the default workflow, use `run` when you want pure testing without the OpenAPI output.

### Target Specific Tests

Focus on specific parts of your test suite:

```bash
# Run all tests in a file
spec_forge run users                # Runs all tests in specs/users.yml

# Run a specific spec
spec_forge run users:destroy_user   # Runs all expectations in the destroy_user spec

# Run specific expectations
spec_forge run users:destroy_user:'DELETE /users/:id'               # Unnamed expectation
spec_forge run users:destroy_user:'DELETE /users/:id - Destroys a User'  # Named expectation
```

## Project Management Commands

### Initialize Project

Set up SpecForge in your project:

```bash
spec_forge init                    # Full setup with OpenAPI configs and factories
spec_forge init --skip-openapi     # Skip OpenAPI configuration files
spec_forge init --skip-factories   # Skip factory setup
```

### Generate Files

Create new test files:

```bash
spec_forge new spec users          # Creates spec_forge/specs/users.yml
spec_forge new factory user        # Creates spec_forge/factories/user.yml
```

## Understanding Expectations

When targeting individual expectations, the format depends on whether the expectation has a name:

```yaml
# specs/users.yml
destroy_user:
  path: /users/:id
  method: delete
  expectations:
  - expect: # Unnamed expectation
      status: 200
  - name: "Destroys a User" # Named expectation
    expect:
      status: 200
```

### Running Named Expectations

For named expectations, use this format:
```bash
# Format: <file>:<spec>:'<verb> <path> - <name>'
spec_forge run users:destroy_user:'DELETE /users/:id - Destroys a User'
```

### Running Unnamed Expectations

For unnamed expectations:
```bash
# Format: <file>:<spec>:'<verb> <path>'
spec_forge run users:destroy_user:'DELETE /users/:id'
```

**Note**: When targeting an unnamed expectation, SpecForge executes all matching expectations within that spec. If you have multiple unnamed expectations with the same verb and path, they will all run.

## Debugging Tests

SpecForge includes powerful debugging capabilities to help diagnose test failures:

```yaml
get_users:
  debug: true  # Enable debugging for all expectations in this spec
  path: /users
  expectations:
  - expect:
      status: 200
```

You can also use these aliases:
- `pry: true`
- `breakpoint: true`

For comprehensive information about debugging including available variables, common scenarios, and advanced techniques, see the [Debugging Guide](Debugging).

## Command Examples

Here are some common workflows:

```bash
# Development workflow
spec_forge serve              # Generate docs if needed and start server for development

# CI/CD pipeline
spec_forge run               # Run tests only, no documentation generation
spec_forge docs --format json --output ./build/api.yml  # Generate docs for deployment

# Working on specific features
spec_forge run users         # Test just the users functionality
spec_forge serve --port 3001 # View docs on custom port

# Documentation iteration
spec_forge docs --fresh      # Force regeneration when tweaking tests
spec_forge serve --fresh     # Force regeneration + serve when tweaking configs
spec_forge serve --ui redoc  # Try different documentation interface
```

## Command Aliases and Shortcuts

SpecForge supports several aliases for convenience:

- `spec_forge` → `spec_forge docs` (default command)
- `--ui swagger` → `--ui swaggerui` (Swagger UI interface)
- `debug: true` → `pry: true` → `breakpoint: true` (debugging flags)

## Working with Multiple Environments

You can configure different base URLs and settings for different environments by modifying your `forge_helper.rb`:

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
