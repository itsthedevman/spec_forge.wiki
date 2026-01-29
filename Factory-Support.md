# Factory Support

SpecForge integrates with FactoryBot to help you create test objects easily. It supports both Ruby factories and YAML-defined factories.

## YAML Factory Definitions

Define factories in YAML files under `spec_forge/factories/`. The filename determines the factory name.

### Basic Factory

```yaml
# spec_forge/factories/user.yml
attributes:
  name: "{{ faker.name.name }}"
  email: "{{ faker.internet.email }}"
  role: "user"
```

This creates a `user` factory you can use as `{{ factories.user }}`.

### Factory Structure

Each factory file supports these root-level sections:

| Section | Purpose |
|---------|---------|
| `attributes:` | Core record data (required) |
| `variables:` | Computed values for use in attributes |
| `traits:` | Named variations of the base factory |
| `model_class:` | Override inferred model class (optional) |

### With Variables

Use `variables:` when you need the same generated value in multiple attributes:

```yaml
# spec_forge/factories/employee.yml
variables:
  hire_date: "{{ faker.date.backward(days: 365) }}"

attributes:
  name: "{{ faker.name.name }}"
  email: "{{ faker.internet.email }}"
  hired_at: "{{ hire_date }}"
  first_review_at: "{{ hire_date }}"  # Same date, 90 days later handled by app
```

### With Traits

Define named variations using `traits:`:

```yaml
# spec_forge/factories/user.yml
attributes:
  name: "{{ faker.name.name }}"
  email: "{{ faker.internet.email }}"
  role: "user"
  active: true

traits:
  admin:
    role: "admin"
  
  inactive:
    active: false
  
  with_department:
    department: "{{ faker.company.department }}"
```

### Custom Model Class

Override the inferred model class when the factory name differs:

```yaml
# spec_forge/factories/admin_user.yml
model_class: User

attributes:
  name: "{{ faker.name.name }}"
  role: "admin"
```

### Complete Example

```yaml
# spec_forge/factories/team_member.yml
model_class: User  # Factory name differs from model

variables:
  hire_date: "{{ faker.date.backward(days: 90) }}"

attributes:
  name: "{{ faker.name.name }}"
  email: "{{ faker.internet.email }}"
  role: "member"
  active: true
  hired_at: "{{ hire_date }}"

traits:
  lead:
    role: "lead"
  
  inactive:
    active: false
  
  veteran:
    hired_at: "{{ faker.date.backward(days: 365) }}"
```

## Factory Configuration

### Automatic Discovery

SpecForge automatically discovers factories in standard paths:

```ruby
SpecForge.configure do |config|
  # Disable automatic factory discovery if needed (default: true)
  config.factories.auto_discover = false
end
```

### Custom Factory Paths

Add custom paths to the factory search list:

```ruby
SpecForge.configure do |config|
  # Add custom factory paths (appends to default paths)
  # Ignored if `auto_discover` is false
  config.factories.paths += ["lib/factories"]
end
```

## Using Factories

Use the `factories.` prefix to create test data:

```yaml
- store:
    user: "{{ factories.user }}"
    post: "{{ factories.post }}"

- name: "Show post"
  request:
    url: "/posts/{{ post.id }}"
  expect:
  - status: 200
    json:
      content:
        title: "{{ post.title }}"
        author:
          name: "{{ post.user.name }}"
```

## Build Strategies

Control how factories create objects using hash form:

```yaml
- store:
    # Default strategy (create)
    regular_user: "{{ factories.user }}"

    # Custom build strategy
    built_user:
      factories.user:
        strategy: build

    # Custom attributes
    admin_user:
      factories.user:
        attributes:
          name: "Admin User"
          role: "admin"

    # Both strategy and attributes
    custom_user:
      factories.user:
        strategy: build
        attributes:
          name: "Custom Name"
          email: "{{ faker.internet.email }}"
```

**Available strategies:**
- `create` (default) -- Persists to database
- `build` -- Instantiates without saving
- `build_stubbed` / `stubbed` -- Creates a stubbed instance
- `attributes_for` -- Returns a hash of attributes

## Using Traits

Apply traits defined in your factory:

```yaml
- store:
    admin:
      factories.user:
        traits: [admin]

    inactive_admin:
      factories.user:
        traits: [admin, inactive]
        attributes:
          department: "Engineering"
```

## Accessing Attributes

Access any attribute or association on a created factory:

```yaml
- store:
    user: "{{ factories.user }}"

- name: "Create post for user"
  request:
    url: /posts
    http_verb: POST
    json:
      title: "{{ faker.lorem.sentence }}"
      author_id: "{{ user.id }}"
      author_name: "{{ user.name }}"
```

## Relationships

Navigate factory associations naturally:

```yaml
- store:
    post: "{{ factories.post }}"

- name: "Show post with associations"
  request:
    url: "/posts/{{ post.id }}"
  expect:
  - status: 200
    json:
      content:
        comments_count: "{{ post.comments.size }}"
        author_name: "{{ post.user.name }}"
```

## Related Documentation

- [Factory Lists](Factory-Lists) -- Creating multiple factory instances
- [Dynamic Features](Dynamic-Features) -- Using factories with other expressions
- [Configuration](Configuration) -- Factory path configuration
