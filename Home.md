# SpecForge Wiki

Welcome to the SpecForge wiki! This serves as the central location for in-depth documentation, guides, and best practices for using SpecForge in your projects.

## What is SpecForge?

SpecForge lets you write API tests in YAML that read like documentation. No Ruby code, no configuration files, no HTTP client setup - just a clear description of what you're testing.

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

## Resources

- [GitHub Repository](https://github.com/itsthedevman/spec_forge)
- [Issue Tracker](https://github.com/itsthedevman/spec_forge/issues)
- [Changelog](https://github.com/itsthedevman/spec_forge/blob/main/CHANGELOG.md)
- [API Documentation](https://itsthedevman.com/docs/spec_forge)