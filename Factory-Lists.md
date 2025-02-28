SpecForge supports creating multiple factory instances at once using the `size` parameter. This feature makes it easier to generate test data for scenarios involving collections of objects.

## Basic Usage

To create multiple instances of a factory, add the `size` parameter to your factory definition:

```yaml
variables:
  # Create a list of 5 users
  users:
    factory.user:
      size: 5
      attributes:
        active: true
```

This will generate an array of 5 user objects, each with `active: true`.

## Strategy Support

Factory lists work with all FactoryBot creation strategies:

```yaml
variables:
  # Create and save 3 users to the database (default strategy)
  saved_users:
    factory.user:
      size: 3
      attributes:
        role: member

  # Build 4 users without saving them
  unsaved_users:
    factory.user:
      strategy: build
      size: 4
      attributes:
        role: guest

  # Generate attribute hashes for 3 users
  user_attributes:
    factory.user:
      strategy: attributes_for
      size: 3
      attributes:
        date_of_birth: faker.date.birthday

  # Create stubbed instances for testing
  stubbed_users:
    factory.user:
      strategy: stubbed  # Shorthand for build_stubbed
      size: 5
      attributes:
        active: true
```

You can also use the explicit list strategies directly:

```yaml
variables:
  # These do the same thing
  users1:
    factory.user:
      strategy: build
      size: 3

  users2:
    factory.user:
      strategy: build_list
      size: 3

  # All supported list strategies
  created_list:
    factory.user:
      strategy: create_list
      size: 3

  built_list:
    factory.user:
      strategy: build_list
      size: 3

  attribute_list:
    factory.user:
      strategy: attributes_for_list
      size: 3

  stubbed_list:
    factory.user:
      strategy: build_stubbed_list
      size: 3
```

## Pair Methods

FactoryBot provides convenience methods for creating exactly two instances:

```yaml
variables:
  # Create a pair of users (same as size: 2)
  user_pair:
    factory.user:
      strategy: create_pair
      attributes:
        active: true

  # Build a pair without saving
  built_pair:
    factory.user:
      strategy: build_pair
      attributes:
        role: guest
```

## Parameter Aliases

For flexibility and readability, you can use `count` as an alias for the `size` parameter:

```yaml
variables:
  # These do the same thing
  users1:
    factory.user:
      size: 3

  users2:
    factory.user:
      count: 3
```

## Accessing List Elements

After creating a list of factory objects, you can access individual elements using standard array access methods:

```yaml
variables:
  users:
    factory.user:
      size: 3
      attributes:
        active: true

  # Access specific elements
  first_user: variables.users.first
  last_user: variables.users.last
  second_user: variables.users.1  # Zero-based index

  # Count the elements
  user_count: variables.users.size
```

<!--
## Example: Testing a Collection Endpoint

Here's a complete example using factory lists to test an endpoint that returns multiple users:

```yaml
list_users:
  path: /users
  variables:
    # Create a list of 3 users
    users:
      factory.user:
        size: 3
        attributes:
          active: true
  expectations:
  - expect:
      status: 200
      json:
        users:
          # Match array properties
          matcher.have_attributes:
            size: 3

          # Match that all users are active
          matcher.all:
            active: true

  - variables:
      # Reference specific users from the list
      first_user: variables.users.first
      third_user: variables.users.2
    expect:
      json:
        users:
          matcher.include:
          - id: variables.first_user.id
            name: variables.first_user.name
          - id: variables.third_user.id
            name: variables.third_user.name
```
-->
