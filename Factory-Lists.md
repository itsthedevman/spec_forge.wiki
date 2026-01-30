# Factory Lists

SpecForge supports creating multiple factory instances at once using the `size` parameter. This feature makes it easier to generate test data for scenarios involving collections of objects.

## Basic Usage

To create multiple instances of a factory, use hash form with the `size` parameter:

```yaml
- store:
    # Create a list of 5 users
    users:
      factories.user:
        size: 5
        attributes:
          active: true
```

This generates an array of 5 user objects, each with `active: true`.

## Strategy Support

Factory lists work with all FactoryBot creation strategies:

```yaml
- store:
    # Create and save 3 users to the database (default strategy)
    saved_users:
      factories.user:
        size: 3
        attributes:
          role: "member"

    # Build 4 users without saving them
    unsaved_users:
      factories.user:
        strategy: build
        size: 4
        attributes:
          role: "guest"

    # Generate attribute hashes for 3 users
    user_attributes:
      factories.user:
        strategy: attributes_for
        size: 3
        attributes:
          date_of_birth: "{{ faker.date.birthday }}"

    # Create stubbed instances for testing
    stubbed_users:
      factories.user:
        strategy: stubbed
        size: 5
        attributes:
          active: true
```

You can also use the explicit list strategies directly:

```yaml
- store:
    # These do the same thing
    users1:
      factories.user:
        strategy: build
        size: 3

    users2:
      factories.user:
        strategy: build_list
        size: 3
```

**All supported list strategies:**
- `create_list` (or just `create` with `size`)
- `build_list` (or just `build` with `size`)
- `attributes_for_list` (or just `attributes_for` with `size`)
- `build_stubbed_list` (or just `stubbed` with `size`)

## Pair Methods

FactoryBot provides convenience methods for creating exactly two instances:

```yaml
- store:
    # Create a pair of users (same as size: 2)
    user_pair:
      factories.user:
        strategy: create_pair
        attributes:
          active: true

    # Build a pair without saving
    built_pair:
      factories.user:
        strategy: build_pair
        attributes:
          role: "guest"
```

**Note:** `create_pair` and `build_pair` are convenience aliases -- they're equivalent to using `size: 2` with the corresponding strategy. Use whichever reads more clearly in your tests.

## Parameter Aliases

For flexibility, you can use `count` as an alias for `size`:

```yaml
- store:
    # These do the same thing
    users1:
      factories.user:
        size: 3

    users2:
      factories.user:
        count: 3
```

## Accessing List Elements

Access individual elements using dot notation with indices or method names:

```yaml
- store:
    users:
      factories.user:
        size: 3
        attributes:
          active: true

- name: "Test with first user"
  request:
    url: "/users/{{ users.first.id }}"
  expect:
  - status: 200

- name: "Test with specific user"
  request:
    url: "/users/{{ users.1.id }}"    # Zero-based index
  expect:
  - status: 200
```

**Available accessors:**
- `{{ list.first }}` -- First element
- `{{ list.last }}` -- Last element
- `{{ list.0 }}`, `{{ list.1 }}`, etc. -- Index-based access (zero-indexed)
- `{{ list.size }}` -- Number of elements

## Example: Testing a Collection Endpoint

```yaml
- store:
    users:
      factories.user:
        size: 3
        attributes:
          active: true

- name: "List returns created users"
  request:
    url: /users
  expect:
  - status: 200
    json:
      content:
        users:
          matcher.have_size: 3
```

## Related Documentation

- [Factory Support](Factory-Support) -- Basic factory usage and configuration
- [Dynamic Features](Dynamic-Features) -- Using factories with other expressions
