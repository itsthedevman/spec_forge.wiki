# Documentation Generation

SpecForge's documentation generation transforms your YAML blueprints into OpenAPI specifications. This guide covers the complete documentation workflow, from basic generation to advanced customization through the configuration system.

> **Note**: SpecForge currently supports OpenAPI 3.0.x specifications. Support for OpenAPI 3.1+ is planned for future releases.

> **Note**: The quality of auto-generated schemas and descriptions will improve in future updates. SpecForge 1.0 introduced response shape validation, which lays the groundwork for richer schema inference. For now, the configuration system lets you polish the generated output to production quality.

## Overview

SpecForge's documentation generation follows this pipeline:

1. **Test Execution**: Runs your SpecForge blueprints and captures successful results
2. **Data Extraction**: Extracts endpoints, request/response structures, and examples
3. **OpenAPI Generation**: Creates base OpenAPI specification from test data
4. **Configuration Enhancement**: Applies your custom configs to enhance the generated spec
5. **Output Generation**: Produces final OpenAPI specification in YAML or JSON

The result is a complete OpenAPI specification that combines the structure discovered from your tests with the polish you define in configuration files.

## Basic Documentation Generation

### Generate Documentation

Create OpenAPI specifications from your blueprints:

```bash
spec_forge docs                    # Smart caching (default)
spec_forge docs --fresh            # Re-run tests, ignore cache
spec_forge docs --format json      # Generate JSON instead of YAML
spec_forge docs --output ./api.yml # Custom output path
```

### View Documentation

Start a local documentation server:

```bash
spec_forge serve                   # Generate docs + serve
spec_forge serve --fresh           # Re-run tests + serve
spec_forge serve --ui redoc        # Use Redoc instead of Swagger UI
spec_forge serve --port 3001       # Custom port (default: 8080)
```

The serve command automatically generates documentation if needed, then starts a web server where you can view your API docs in either Swagger UI or Redoc.

## What Gets Generated Automatically

SpecForge extracts this information from your successful tests:

**From Test Structure:**
- API endpoints (paths and HTTP methods)
- Request parameters (path, query, headers)
- Request body examples and structure
- Response status codes
- Response body examples and structure
- Response headers (only those you explicitly test)

**Basic Schema Inference:**
- Data types (string, integer, boolean, array, object)
- Required vs optional fields
- Basic format detection (UUID, email patterns, etc.)

**Example Generation:**
- Real request/response examples from your test data
- Multiple examples when you have multiple test cases

## Configuration System

The configuration system lets you enhance the automatically generated OpenAPI specification with professional documentation details.

### Configuration Structure

The configuration system treats the directory structure like a hash, with two special directories that become keys:

```
spec_forge/
└── openapi/
    └── config/
        ├── openapi.yml               # Root configuration (merged into root)
        ├── info.yml                  # Also root (all files merged together)
        ├── tags.yml                  # Also root (organize however you want)
        ├── paths/                    # Becomes the "paths" key
        │   ├── users.yml             #   All files merged together
        │   └── posts.yml             #   under paths: {}
        └── components/               # Becomes the "components" key
            ├── schemas.yml           #   All files merged under
            ├── security.yml          #   components: {}
            └── any-name.yml          #   (no nested key magic)
```

Only `paths/` and `components/` directories get special treatment. Everything else is just for organization -- you can split your root config across multiple files or organize component files however makes sense for your project.

### Root Configuration

The `openapi.yml` file defines your API's basic information:

```yaml
# spec_forge/openapi/config/openapi.yml
info:
  title: My API
  version: 1.0.0
  description: |
    A comprehensive API for managing users and content.

    This API provides endpoints for user management, content creation,
    and administrative functions.
  contact:
    name: API Support
    email: support@example.com
  license:
    name: MIT
    url: https://opensource.org/licenses/MIT

servers:
- url: https://api.example.com
  description: Production server
- url: https://staging-api.example.com
  description: Staging server

tags:
- name: Users
  description: User account management
- name: Posts
  description: Blog post management
```

### Path Configuration

Enhance specific endpoints with detailed documentation:

```yaml
# spec_forge/openapi/config/paths/users.yml
/users:
  get:
    tags: ["Users"]
    summary: "List all users"
    description: |
      Returns a paginated list of users. Supports filtering by role
      and searching by name or email.
    parameters:
    - name: limit
      in: query
      description: "Maximum number of results to return"
      schema:
        type: integer
        default: 20
        minimum: 1
        maximum: 100
    - name: role
      in: query
      description: "Filter users by role"
      schema:
        type: string
        enum: ["admin", "user", "guest"]
    responses:
      "200":
        description: "List of users"
        content:
          application/json:
            schema:
              type: object
              properties:
                total:
                  type: integer
                users:
                  type: array
                  items:
                    $ref: "#/components/schemas/User"
      "401":
        description: "Authentication required"
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/Error"
    security:
    - bearerAuth: []

  post:
    tags: ["Users"]
    summary: "Create a new user"
    description: "Creates a new user account with the provided information"
    requestBody:
      required: true
      content:
        application/json:
          schema:
            type: object
            required: ["name", "email", "password"]
            properties:
              name:
                type: string
                example: "John Doe"
              email:
                type: string
                format: email
                example: "john@example.com"
              password:
                type: string
                format: password
                minLength: 8
              role:
                type: string
                enum: ["user", "admin"]
                default: "user"
    responses:
      "201":
        description: "User created successfully"
        content:
          application/json:
            schema:
              type: object
              properties:
                user:
                  $ref: "#/components/schemas/User"
      "400":
        description: "Invalid input data"
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/Error"
```

### Schema Components

Define reusable schemas for consistent documentation:

```yaml
# spec_forge/openapi/config/components/schemas/user.yml
schemas:
  User:
    type: object
    required:
    - id
    - name
    - email
    - role
    properties:
      id:
        type: integer
        format: int64
        description: "Unique identifier for the user"
        example: 42
      name:
        type: string
        description: "Full name of the user"
        example: "Jane Smith"
      email:
        type: string
        format: email
        description: "Email address of the user"
        example: "jane@example.com"
      role:
        type: string
        enum: ["admin", "user", "guest"]
        description: "User role determining permissions"
        example: "user"
      created_at:
        type: string
        format: date-time
        description: "When the user account was created"
        example: "2023-01-15T14:30:00Z"
```

```yaml
# spec_forge/openapi/config/components/schemas/error.yml
schemas:
  Error:
    type: object
    required:
    - error
    properties:
      error:
        type: string
        description: "Error message"
        example: "Resource not found"
      errors:
        type: array
        description: "Detailed validation errors"
        items:
          type: object
          properties:
            field:
              type: string
              description: "Field that failed validation"
            message:
              type: string
              description: "Validation error message"
```

### Security Schemes

Define authentication methods:

```yaml
# spec_forge/openapi/config/components/security.yml
securitySchemes:
  bearerAuth:
    type: http
    scheme: bearer
    bearerFormat: JWT
    description: "JWT token authentication"
  apiKey:
    type: apiKey
    in: header
    name: X-API-Key
    description: "API key for service-to-service calls"
```

## How Merging Works

SpecForge deep-merges your configuration with the generated specification. Your config values override generated ones at matching paths.

**Generated from tests:**

```yaml
/users:
  get:
    summary: "GET /users"              # Auto-generated placeholder
    description: ""                     # Empty
    responses:
      "200":
        description: ""                 # Empty
        content:
          application/json:
            schema:
              type: object              # Inferred from response
            examples:
              example1:                 # Real test data
                value:
                  users: [...]
    security: []
    operationId: "listUsers1234"        # Auto-unique
    parameters: []
```

**Your configuration:**

```yaml
/users:
  get:
    tags: ["Users"]
    summary: "List all users"
    description: "Returns a paginated list of users"
    parameters:
    - name: limit
      in: query
      description: "Maximum results"
      schema:
        type: integer
        default: 20
    responses:
      "200":
        description: "List of users"
        content:
          application/json:
            schema:
              type: object
              properties:
                total:
                  type: integer
                users:
                  type: array
                  items:
                    $ref: "#/components/schemas/User"
```

**Final merged output:**

```yaml
/users:
  get:
    tags: ["Users"]                             # From config
    summary: "List all users"                   # From config (overrides generated)
    description: "Returns a paginated list..."  # From config (overrides empty)
    parameters:                                 # From config
    - name: limit
      in: query
      description: "Maximum results"
      schema:
        type: integer
        default: 20
    responses:
      "200":
        description: "List of users"            # From config (overrides empty)
        content:
          application/json:
            schema:
              type: object                      # Structure from test + config
              properties:
                total:                          # From config
                  type: integer
                users:                          # From config
                  type: array
                  items:
                    $ref: "#/components/schemas/User"
    security: []                                # From generated
    operationId: "listUsers1234"                # From generated (auto-unique)
```

## Advanced Customization

### Excluding Steps from Documentation

Use `documentation: false` to exclude specific steps from the generated docs while still running them as tests:

```yaml
# This step runs but doesn't appear in documentation
- name: "Internal health check"
  documentation: false
  request:
    url: /internal/health
  expect:
  - status: 200
```

This is useful for setup steps, internal endpoints, or test scaffolding that shouldn't be part of your public API docs.

### Custom Examples

Override generated examples with more appropriate ones:

```yaml
# In your path configuration
requestBody:
  content:
    application/json:
      examples:
        minimal:
          summary: "Minimal user creation"
          value:
            name: "John Doe"
            email: "john@example.com"
        complete:
          summary: "Complete user profile"
          value:
            name: "Jane Smith"
            email: "jane@example.com"
            role: "admin"
            department: "Engineering"
```

## Best Practices

### Test Coverage for Documentation

Write tests that cover the scenarios you want documented:

```yaml
# Good: Covers both success and error cases
- name: "Create user - success"
  request:
    url: /users
    http_verb: POST
    json:
      name: "{{ faker.name.name }}"
      email: "{{ faker.internet.email }}"
  expect:
  - status: 201

- name: "Create user - missing fields"
  request:
    url: /users
    http_verb: POST
    json: {}
  expect:
  - status: 422
```

### Configuration Organization

Since the config directory structure maps to OpenAPI keys, organize files logically within each directory:

```
config/
├── openapi.yml           # Root info, servers, tags
├── paths/
│   ├── users.yml         # All /users/* endpoints
│   ├── posts.yml         # All /posts/* endpoints
│   └── auth.yml          # All /auth/* endpoints
└── components/
    ├── schemas/
    │   ├── user.yml      # User schema definition
    │   ├── post.yml      # Post schema definition
    │   └── error.yml     # Common error schemas
    └── security_schemes.yml  # Authentication schemes
```

### Schema Reuse

Use `$ref` to avoid duplication and maintain consistency. This follows standard [OpenAPI 3.0 specification patterns](https://spec.openapis.org/oas/v3.0.4.html#reference-object):

```yaml
# Define once in schemas/
User:
  type: object
  properties:
    id:
      type: integer
    name:
      type: string

# Reference everywhere
responses:
  "200":
    content:
      application/json:
        schema:
          $ref: "#/components/schemas/User"
```

### Documentation-Driven Development

Use SpecForge to drive both your tests and documentation:

1. **Write tests first**: Define the API behavior you want
2. **Generate basic docs**: See what SpecForge extracts
3. **Enhance with configs**: Add professional polish
4. **Iterate**: Refine both tests and configs together

## Caching and Performance

SpecForge uses intelligent caching to avoid re-running tests when only viewing or tweaking documentation:

### Cache Behavior

```bash
spec_forge docs              # Uses cache if blueprint files haven't changed
spec_forge docs --fresh      # Forces test re-execution
```

The cache is invalidated when blueprint files are modified. Configuration and factory files don't affect cache validity since they don't impact test execution.

### Cache Location

Cache files are stored in:

```
spec_forge/openapi/generated/.cache/
├── endpoints.yml    # Extracted test data
└── blueprints.yml   # Blueprint file modification times
```

## Troubleshooting

### Validation Errors

SpecForge validates generated OpenAPI specifications using the [`openapi3_parser`](https://github.com/kevindew/openapi3_parser) gem:

```bash
spec_forge docs                     # Validates by default
spec_forge docs --skip-validation   # Skip validation for debugging
```

When validation fails, you'll see detailed error messages:

```
========================================
🚨 Validation Errors
========================================

Field errors (resolve these first):

Error #1:
  Message: Unexpected fields: tag
  Location: GET /posts → responses/200
  Type: Response

-------

Other validation errors:

Error #2:
  Message: Invalid type. Expected Array
  Location: GET /posts → tags
  Type: Array

Total errors: 2
error: SpecForge::Error::InvalidOASDocument. Use --trace to view backtrace
```

These errors typically indicate:
- **Unexpected fields**: Extra properties in your config that don't belong in OpenAPI specs
- **Invalid types**: Wrong data types (like a string where an array is expected)
- **Missing required fields**: OpenAPI-required properties that are missing from your configuration

## Output Formats

SpecForge supports multiple output formats:

```bash
spec_forge docs --format yml      # YAML output (default)
spec_forge docs --format yaml     # YAML output (alias)
spec_forge docs --format json     # JSON output
```

The generated files are saved to:

```
spec_forge/openapi/generated/
├── openapi.yml      # YAML format
├── openapi.json     # JSON format
└── .cache/          # Cache directory
```

## Integration with CI/CD

Use SpecForge in your deployment pipeline:

```bash
# In your CI/CD pipeline
spec_forge docs --format json --output ./build/api.json
```

This creates deployment-ready OpenAPI specifications that you can:
- Serve through API documentation platforms
- Import into API management tools
- Use for client SDK generation
- Deploy to documentation hosting services

The combination of working tests and professional documentation makes SpecForge an excellent choice for API-first development workflows where documentation accuracy is critical.

## Related Documentation

- [Writing Tests](Writing-Tests) -- Blueprint syntax and structure
- [Step Reference](Step-Reference) -- Complete step configuration options
- [Running Tests](Running-Tests) -- CLI commands and options
- [Configuration](Configuration) -- Global settings and setup
