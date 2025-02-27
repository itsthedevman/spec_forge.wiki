# Dynamic Features

SpecForge offers several ways to make your tests more dynamic and data-driven.

## Variables

Variables let you define and reuse values throughout your specs:

```yaml
list_posts:
  variables:
    author: factories.user
    category_name: faker.lorem.word
  query:
    author_id: variables.author.id
    category: variables.category_name
  expectations:
  - expect:
      status: 200
      json:
        posts:
          matcher.include:
          - author:
              id: variables.author.id
              name: variables.author.name
            category: variables.category_name
```

Variables can be defined at both the spec and expectation level, with expectation-level variables taking precedence.

## Transformations

Transform data using built-in helpers:

```yaml
create_user:
  variables:
    first_name: faker.name.first_name
    last_name: faker.name.last_name
    full_name:
      transform.join:
      - variables.first_name
      - " "
      - variables.last_name
  body:
    name: variables.full_name
    email: faker.internet.email
```

## Chaining

Access nested attributes and methods through chaining:

```yaml
list_posts:
  variables:
    # Factory chaining examples
    owner: factories.user              # Creates a user
    name: factories.user.name          # Gets just the name
    company: variables.owner.company   # Access factory attributes

    # Variable chaining for relationships
    first_post: variables.user.posts.first

    # You can use array indices directly
    comment_author: variables.first_post.comments.2.author.name

    # Faker method chaining
    lowercase_email: faker.internet.email.downcase
    title_name: faker.name.first_name.titleize
```

## Using Faker

Access any Faker method using the `faker` namespace:

```yaml
create_user:
  variables:
    username: faker.internet.username
    email: faker.internet.email
    address:
      street: faker.address.street_address
      city: faker.address.city
      state: faker.address.state
      zip: faker.address.zip_code
  body:
    username: variables.username
    email: variables.email
    address: variables.address
```

## Using Factories

Generate test objects using FactoryBot through the `factories` namespace:

```yaml
create_post:
  variables:
    user: factories.user
    category: factories.category
  body:
    title: faker.lorem.sentence
    content: faker.lorem.paragraphs
    user_id: variables.user.id
    category_id: variables.category.id
```

## Variable Scope

Variables defined at the spec level are available to all expectations. Variables defined at the expectation level are only available to that expectation and override spec-level variables with the same name:

```yaml
create_user:
  variables:
    email: faker.internet.email
  expectations:
  - expect:
      status: 201
  - variables:
      email: invalid_email  # Overrides spec-level email
    expect:
      status: 422
```
