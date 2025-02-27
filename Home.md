# SpecForge Wiki

Welcome to the SpecForge wiki! This serves as the central location for in-depth documentation, guides, and best practices for using SpecForge in your projects.

## What is SpecForge?

SpecForge lets you write API tests in YAML that read like documentation. Under the hood, you get all the power of RSpec's matchers, Faker's data generation, and FactoryBot's test objects without writing Ruby code.

```yaml
user_profile:
  path: /users/1
  expectations:
  - expect:
      status: 200
      json:
        name: kind_of.string
        email: /@/
```

That's a complete test. No Ruby code, no configuration files, no HTTP client setup - just a clear description of what you're testing.

## Why SpecForge?

SpecForge shines when you need:

1. **Living Documentation**: Tests serve as clear, maintainable documentation of your API's expected behavior.
2. **Power Without Complexity**: Get the benefits of Ruby-based tests (dynamic data, factories, matchers) without writing Ruby code.
3. **Quick Setup**: Start testing APIs without configuring HTTP clients or writing boilerplate code.
4. **Gradual Adoption**: Use alongside your existing test suite. Keep complex tests in RSpec while making simple API tests more accessible.
5. **Accessible API Testing**: Non-developers can write and maintain tests without Ruby knowledge. The YAML syntax reads like documentation.

## Quick Navigation

- [Getting Started](Getting-Started)
- [Installation](Installation)
- [Running Tests](Running-Tests)
- [Configuration](Configuration)
- [Writing Tests](Writing-Tests)
- [Dynamic Features](Dynamic-Features)
- [Factory Support](Factory-Support)
- [RSpec Matchers](RSpec-Matchers)
- [How Tests Work](How-Tests-Work)
- [Contributing](Contributing)

## Resources

- [GitHub Repository](https://github.com/itsthedevman/spec_forge)
- [Issue Tracker](https://github.com/itsthedevman/spec_forge/issues)
- [Changelog](https://github.com/itsthedevman/spec_forge/blob/main/CHANGELOG.md)
- [API Documentation](https://itsthedevman.com/docs/spec_forge)
