Welcome to the SpecForge wiki! This serves as the central location for in-depth documentation, guides, and best practices for using SpecForge in your projects.

## What is SpecForge?

SpecForge lets you write API tests in YAML that read like documentation. Under the hood, you get all the power of RSpec's matchers, Faker's data generation, and FactoryBot's test objects without writing Ruby code.

```yaml
show_user:
  path: /users/{id}
  variables:
    expected_status: 200
    user_id: 1
  query:
    id: variables.user_id
  expectations:
  - expect:
      status: variables.expected_status
      json:
        name: kind_of.string
        email:
          matcher.and:
          - kind_of.string
          - /@/
```

That's a complete test. No Ruby code, no configuration files, no HTTP client setup - just a clear description of what you're testing.

## Why SpecForge?

SpecForge shines when you need:

1. **Living Documentation**: Your tests should serve as clear, readable documentation of your API's behavior.
2. **Reduce Boilerplate**: Write tests without repetitive setup code and HTTP configuration.
3. **Quick Setup**: Start testing APIs in minutes instead of spending hours on test infrastructure.
4. **Gradual Adoption**: Use alongside your existing test suite, introducing it incrementally where it makes sense.
5. **Developer & QA Collaboration**: Create a testing format that everyone can understand and maintain, regardless of Ruby expertise.

## Quick Navigation

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Writing Tests](Writing-Tests)
- [Running Tests](Running-Tests)
- [Dynamic Features](Dynamic-Features)
- [Factory Support](Factory-Support)
- [RSpec Matchers](RSpec-Matchers)
- [Context System](Context-System)
- [Callbacks](Callbacks)
- [How Tests Work](How-Tests-Work)
- [Contributing](Contributing)

## Resources

- [GitHub Repository](https://github.com/itsthedevman/spec_forge)
- [Issue Tracker](https://github.com/itsthedevman/spec_forge/issues)
- [Changelog](https://github.com/itsthedevman/spec_forge/blob/main/CHANGELOG.md)
- [API Documentation](https://itsthedevman.com/docs/spec_forge)
