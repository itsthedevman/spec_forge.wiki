This guide will help you quickly set up SpecForge and write your first API tests.

## Installation

Add this line to your application's Gemfile:

```ruby
gem "spec_forge"
```

And then execute:

```bash
bundle install
```

Or install it yourself as:

```bash
gem install spec_forge
```

## Initial Setup

Initialize the required directory structure:

```bash
spec_forge init
```

Or with bundle:
```bash
bundle exec spec_forge init
```

This creates the `spec_forge` directory containing:
- `factories/` - Where factory definitions live
- `specs/` - Where your test specifications go
- `forge_helper.rb` - The central configuration file

## Basic Configuration

Open the `forge_helper.rb` file and configure your base API settings:

```ruby
SpecForge.configure do |config|
  # Base URL for all requests
  config.base_url = "http://localhost:3000"

  # Default headers sent with every request
  config.headers = {
    "Content-Type" => "application/json",
    "Accept" => "application/json"
  }
end
```

## Forging Your First Test

Let's write a simple test to verify a user endpoint. Create a new spec file:

```bash
spec_forge new spec users
```

This creates `spec_forge/specs/users.yml`. Edit it with a simple test:

```yaml
get_user:
  path: /users/1
  method: GET
  expectations:
  - expect:
      status: 200
      json:
        id: 1
        name: kind_of.string
        email: /@/
```

## Running Tests

Run your tests with:

```bash
spec_forge run
```

Since `run` is the default command, you can simply use:

```bash
spec_forge
```

Run a specific file:

```bash
spec_forge users
```

Run a specific test:

```bash
spec_forge users:get_user
```

## Using Dynamic Data

SpecForge integrates with Faker and FactoryBot for generating test data:

```yaml
create_user:
  path: /users
  method: POST
  variables:
    username: faker.internet.username
    user: factories.user
  body:
    name: variables.username
    email: faker.internet.email
    company_id: variables.user.company.id
  expectations:
  - expect:
      status: 201
```

## Next Steps

Now that you have a basic understanding of SpecForge, explore these topics:

- [Configuration](Configuration) - Detailed configuration options
- [Writing Tests](Writing-Tests) - Learn the test structure
- [Factory Support](Factory-Support) - Working with test data
- [Dynamic Features](Dynamic-Features) - Variables, transformations, and more
- [Context System](Context-System) - Share state between tests using global variables and the store system
- [Callbacks](Callbacks) - Hook into the test lifecycle with custom Ruby code

## Advanced Features

SpecForge includes powerful features for building sophisticated test suites:

- **Context System** - Manage test state with global variables and a store system for sharing data between tests
- **Callbacks** - Run custom code at specific points in the test lifecycle
- **Compound Matchers** - Combine multiple validations with `matcher.and`
- **Advanced Matching** - Validate response structure with specialized matchers like `have_size`

These advanced features give you the flexibility to test complex API behaviors while maintaining the clean, declarative YAML syntax that makes SpecForge special.
