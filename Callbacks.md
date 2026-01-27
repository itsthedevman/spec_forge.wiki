# Callbacks

Callbacks let you run custom Ruby code at specific points during test execution. Use them for database setup, cleanup, logging, or any custom logic your tests need.

## Registering Callbacks

Register callbacks in `forge_helper.rb`:

```ruby
SpecForge.configure do |config|
  config.register_callback(:seed_database) do |context|
    User.create!(email: "test@test.com")
  end

  config.register_callback(:cleanup) do |context|
    DatabaseCleaner.clean
  end
end
```

## Using Callbacks

### Direct Invocation with `call:`

Execute a callback immediately as a step:

```yaml
- call: seed_database

- name: "Test with seeded data"
  request:
    url: /users
```

### With Arguments

```yaml
- call:
    name: create_users
    arguments:
      count: 10
      role: "admin"
```

```ruby
config.register_callback(:create_users) do |context, count:, role:|
  count.times { User.create!(role: role) }
end
```

### As Lifecycle Hooks

Attach callbacks to lifecycle events:

```yaml
- hook:
    before_blueprint: seed_database
    after_blueprint: cleanup

- name: "Tests run with seeded data"
  request:
    url: /users
```

## Lifecycle Events

| Event | When It Runs |
|-------|--------------|
| `before_forge` | Once before all blueprints |
| `after_forge` | Once after all blueprints |
| `before_blueprint` | Before each blueprint file |
| `after_blueprint` | After each blueprint file |
| `before_step` | Before each step |
| `after_step` | After each step |

## The Context Object

Every callback receives a `context` parameter. The available properties depend on the hook type:

| Hook Level | Available Properties |
|------------|---------------------|
| Forge hooks | `variables`, `forge` |
| Blueprint hooks | `variables`, `forge`, `blueprint` |
| Step hooks | `variables`, `forge`, `blueprint`, `step` |
| `after_step` | All above + `error` (if step failed) |

The context also provides `success?` and `failure?` methods:

```ruby
config.register_callback(:log_step) do |context|
  puts "Step: #{context.step&.name}"
  puts "Variables: #{context.variables.inspect}"
  
  if context.failure?
    puts "Error: #{context.error.message}"
  end
end
```

## Configuration-Level Hooks

Register hooks directly in configuration:

```ruby
SpecForge.configure do |config|
  # Named callback attached to event
  config.register_callback(:log_start) do |context|
    puts "Starting tests..."
  end
  config.before(:forge, :log_start)

  # Inline hook
  config.after(:step) do |context|
    next unless context.step&.request?
    puts "Completed: #{context.step.name}"
  end
end
```

## Inheriting Hooks with `shared:`

Apply hooks to all nested steps:

```yaml
- name: "Database transaction wrapper"
  shared:
    hook:
      before_step: start_transaction
      after_step: rollback_transaction
  steps:
  - name: "Create user"
    request:
      url: /users
      http_verb: POST

  - name: "Delete user"
    request:
      url: /users/1
      http_verb: DELETE
```

## Related Documentation

- [Configuration](Configuration) — Registering callbacks
- [Step Reference](Step-Reference) — `hook:` and `call:` syntax
- [Context System](Context-System) — Variable access in callbacks
