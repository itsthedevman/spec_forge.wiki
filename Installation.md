# Installation

## Compatibility

Currently tested on:
- MRI Ruby 3.2+
- NixOS (see `flake.nix` for details)

## Installing the Gem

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

## Forging Your First Test

Let's write a simple test to verify a user endpoint. Create a new spec file:

```bash
spec_forge new spec users
```

This creates `spec_forge/specs/users.yml`. Here's a basic example:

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

Run your tests with:

```bash
spec_forge run
```

Since `run` is the default command, you can just use:

```bash
spec_forge
```

## Next Steps

- Learn how to [run specific tests](Running-Tests)
- Configure SpecForge for your project in [Configuration](Configuration)
- Learn more about [writing tests](Writing-Tests)
