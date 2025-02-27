# Factory Support

SpecForge integrates with FactoryBot to help you create test objects easily. It supports both Ruby factories and YAML-defined factories.

## Automatic Discovery

SpecForge automatically discovers factories in standard paths:

```ruby
SpecForge.configure do |config|
  # Disable automatic factory discovery if needed (default: true)
  config.factories.auto_discover = false
end
```

## Custom Factory Paths

Add custom paths to the factory search list:

```ruby
SpecForge.configure do |config|
  # Add custom factory paths (appends to default paths)
  # Ignored if `auto_discovery` is false
  config.factories.paths += ["lib/factories"]
end
```

## Using Factories

Use factories to create test data:

```yaml
show_post:
  path: /posts/{id}
  variables:
    user: factories.user
    post: factories.post
  query:
    id: variables.post.id
  expectations:
  - expect:
      status: 200
      json:
        title: variables.post.title
        author:
          name: variables.post.user.name
```

## Factory Build Strategies

Control how factories create objects and customize their attributes:

```yaml
create_user:
  variables:
    # Default strategy (create)
    regular_user: factories.user

    # Custom build strategy and attributes
    custom_user:
      factory.user:
        strategy: build    # 'create' (default) or 'build'
        attributes:
          name: "Custom Name"
          email: faker.internet.email
```

## YAML Factory Definitions

Define factories in YAML with a simple syntax:

```yaml
# spec_forge/factories/user.yml
user:
  class: User  # Optional model class name
  variables:
    department: faker.company.department
    team_size:
      faker.number.between:
        from: 5
        to: 20
  attributes:
    name: faker.name.name
    email: faker.internet.email
    role: admin
    department: variables.department
    team_count: variables.team_size
```

## Accessing Factory Attributes

You can access any attribute of a created factory:

```yaml
create_post:
  variables:
    user: factories.user
  body:
    title: faker.lorem.sentence
    content: faker.lorem.paragraphs
    author_id: variables.user.id
    author_name: variables.user.name
    company: variables.user.company.name
```

## Relationships

Factories can include relationships:

```yaml
show_post:
  path: /posts/{id}
  variables:
    # Creates a post with associated user, comments, and tags
    post: factories.post
  query:
    id: variables.post.id
  expectations:
  - expect:
      status: 200
      json:
        comments_count: variables.post.comments.size
        author_name: variables.post.user.name
```
