# Running Tests

As your test suite grows, you'll want more control over which tests to run. SpecForge provides several ways to target specific tests.

## Running All Tests

To run your entire test suite:

```bash
spec_forge run
```

Since `run` is the default command, you can simply use:

```bash
spec_forge
```

## Targeting Specific Files

When working on a specific feature, run tests from a single file:

```bash
spec_forge users # Runs all tests in specs/users.yml
```

## Targeting Specific Specs

Focus on a specific endpoint by running a single spec:

```bash
spec_forge users:destroy_user # Runs all expectations in the destroy_user spec
```

## Targeting Individual Expectations

You can also run individual expectations within a spec. The format depends on whether the expectation has a name:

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

For named expectations:
```bash
# Format: <file>:<spec>:'<verb> <path> - <name>'
spec_forge users:destroy_user:'DELETE /users/:id - Destroys a User'
```

### Running Unnamed Expectations

For unnamed expectations:
```bash
# Format: <file>:<spec>:'<verb> <path>'
spec_forge users:destroy_user:'DELETE /users/:id'
```

**Note**: When targeting an unnamed expectation, SpecForge executes all matching expectations within that spec. This means if you have multiple unnamed expectations with the same verb and path, they will all run.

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

For comprehensive information about debugging including available variables, common scenarios, and advanced techniques, see the [Debugging Guide](Debugging.md).
