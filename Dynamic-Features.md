SpecForge offers several ways to make your tests more dynamic and data-driven.

## Variables System

### Local Variables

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

### Global Variables

For data shared across multiple specs in a file, use global variables:

```yaml
global:
  variables:
    expected_status: 200
    admin_role: "admin"

list_users:
  path: /users
  expectations:
    - expect:
        status: global.variables.expected_status

create_user:
  path: /users
  method: POST
  body:
    name: faker.name.name
    role: global.variables.admin_role
  expectations:
    - expect:
        status: 201
        json:
          role: global.variables.admin_role
```

See [Context System](Context-System.md#global-variables) for more details.

## Data Generation

### Using Faker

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

### Using Factories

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

## Data Manipulation

### Transformations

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

### Chaining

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

## State Management

### Store Functionality

Store and reference API responses between tests:

```yaml
create_user:
  path: "/users"
  method: post
  body:
    name: faker.name.name
    email: faker.internet.email
  store_as: new_user  # Store this response
  expectations:
  - expect:
      status: 201

get_user:
  path: "/users/{id}"
  query:
    id: store.new_user.body.id  # Reference stored data
  expectations:
  - expect:
      status: 200
      json:
        email: store.new_user.body.email
```

See [Context System](Context-System.md#the-store-system) for more details.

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

See [Context System](Context-System.md#variables-system) for more details.
