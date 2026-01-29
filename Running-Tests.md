# Running Tests

SpecForge provides CLI commands for running tests, generating documentation, and managing your project.

## Quick Reference

```bash
spec_forge run                    # Run all blueprints
spec_forge run users              # Run specific blueprint
spec_forge run --tags smoke       # Run by tag
spec_forge docs                   # Generate OpenAPI docs
spec_forge serve                  # Serve docs in browser
```

## Running Blueprints

### Run All

```bash
spec_forge run
```

Executes all blueprints in `spec_forge/blueprints/`.

### Run Specific Files

```bash
# Single blueprint
spec_forge run users

# Blueprint in subdirectory
spec_forge run integration/auth
```

### Filter by Tags

```bash
# Run steps with specific tags (OR logic)
spec_forge run --tags smoke
spec_forge run --tags smoke,auth

# Exclude steps with specific tags
spec_forge run --skip-tags slow

# Combine inclusion and exclusion
spec_forge run --tags smoke --skip-tags integration
```

**Tag precedence:** `--skip-tags` wins over `--tags` when a step has both.

### Filtering Examples

```yaml
# blueprints/users.yml
- name: "Quick health check"
  tags: [smoke, fast]
  request:
    url: /health

- name: "Full user workflow"
  tags: [integration, slow]
  steps:
  - name: "Create user"
    tags: [write]
    request:
      url: /users
      http_verb: POST
```

```bash
# Run only smoke tests
spec_forge run --tags smoke

# Run everything except slow tests
spec_forge run --skip-tags slow

# Run smoke tests from users blueprint only
spec_forge run users --tags smoke
```

## Verbosity Levels

Control output detail with verbosity flags:

| Flag | Level | Shows |
|------|-------|-------|
| (none) | 0 | Minimal, dots for progress, summary only |
| `--verbose` | 1 | All steps with pass/fail status |
| `--debug` | 2 | Add request/response for failures |
| `--trace` | 3 | Show request/response for all steps |

### Default Output (Level 0)

```
..........................................
1 blueprint, 20 steps, 42 expectations, 0 failures

Finished in 0.076s
```

### Verbose Output (Level 1)

```bash
spec_forge run --verbose
```

```
[forge] Ignited ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[users] Setup ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[users:04] (unnamed) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ⚑ Store "auth_token"
  ⚑ Store "base_url"

[users:12] List Users ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  → GET /api/users
  ✓ (2/2 passed)

[users:25] Create User ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  → POST /api/users
  ✓ (3/3 passed)
  ⚑ Store "user_id"
```

### Debug Output (Level 2)

```bash
spec_forge run --debug
```

Shows request/response context for failures:

```
[users:25] Create User ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  → POST /api/users
  ✗ (2/3 failed)

      JSON content
      .status: expected: "active"
             got: "pending"

      ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

      Request:
        url: "/api/users"
        http_verb: POST
        body:
          name: Jane Smith
          email: jane@example.com

      Response:
        status: 201
        body:
          id: 42
          name: Jane Smith
          status: pending

      Variables:
        auth_token: Bearer abc123...
        base_url: "/api"
```

### Trace Output (Level 3)

```bash
spec_forge run --trace
```

Shows full request/response for all steps, including passing ones:

```
[users:12] List Users ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  → GET /api/users
  ✓ (2/2 passed)

  Request:
    base_url: http://localhost:3000
    url: "/api/users"
    http_verb: GET
    headers:
      authorization: Bearer abc123...

  Response:
    status: 200
    body:
      - id: 1
        name: Alice
      - id: 2
        name: Bob

  Variables:
    auth_token: Bearer abc123...
    base_url: "/api"

  Expectations:
    - status: eq 200
      json:
        schema:
          type: array
          pattern:
            id: integer
            name: string
```

## Documentation Commands

### Generate OpenAPI Docs

```bash
spec_forge docs                    # Generate (uses cache if available)
spec_forge docs --fresh            # Force regeneration
spec_forge docs --format json      # JSON instead of YAML
spec_forge docs --output api.yml   # Custom output path
```

### Serve Documentation

```bash
spec_forge serve                   # Generate + serve
spec_forge serve --fresh           # Force regeneration + serve
spec_forge serve --port 3001       # Custom port (default: 8080)
spec_forge serve --ui redoc        # Use Redoc instead of Swagger UI
```

Opens your browser automatically to view the documentation.

## Project Commands

### Initialize

```bash
spec_forge init                    # Full setup
spec_forge init --skip-openapi     # Skip OpenAPI config files
spec_forge init --skip-factories   # Skip factory setup
```

### Generate Files

```bash
spec_forge new blueprint users     # Create blueprints/users.yml
spec_forge new factory user        # Create factories/user.yml
```

## Environment Variables

Configure different environments via environment variables:

```bash
# Local development (default)
spec_forge run

# Staging
API_BASE_URL=https://staging.example.com spec_forge run

# Production (docs only, typically)
API_BASE_URL=https://api.example.com spec_forge docs
```

Set these in your `forge_helper.rb`:

```ruby
SpecForge.configure do |config|
  config.base_url = ENV.fetch("API_BASE_URL", "http://localhost:3000")
end
```

## Common Workflows

### Development

```bash
# Quick feedback loop
spec_forge run users --verbose

# Debug a failing test
spec_forge run users --tags failing --debug

# View docs while developing
spec_forge serve
```

### CI/CD Pipeline

```bash
# Run all tests
spec_forge run

# Generate docs for deployment
spec_forge docs --format json --output ./build/openapi.json
```

### Working on Features

```bash
# Test just the feature you're building
spec_forge run --tags users

# Exclude slow integration tests during development
spec_forge run --skip-tags slow,integration

# Full suite before committing
spec_forge run
```

### Documentation Iteration

```bash
# Force fresh generation when tweaking tests
spec_forge docs --fresh

# Preview with different UI
spec_forge serve --ui redoc
```

## Related Documentation

- [Writing Tests](Writing-Tests) -- Blueprint syntax
- [Configuration](Configuration) -- Environment setup
- [Documentation Generation](Documentation-Generation) -- OpenAPI options
