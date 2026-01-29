# Contributing

Thank you for considering contributing to SpecForge! This guide explains how to contribute to the project effectively.

## Code of Conduct

This project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms.

## Ways to Contribute

There are many ways to contribute to SpecForge:

1. **Report bugs**: If you find a bug, please open an issue on GitHub
2. **Suggest features**: If you have an idea for a new feature, open an issue
3. **Improve documentation**: Help improve the wiki or code documentation
4. **Submit code**: Fix bugs or implement new features

## Development Process

1. Fork the repository
2. Clone your fork to your local machine
3. Create a branch for your changes:

```bash
git checkout -b feature/my-new-feature
```

4. Make your changes, adding tests for any new functionality
5. Run the tests:

```bash
bundle exec rspec
```

6. Run the linter:

```bash
bundle exec standardrb
```

7. Update documentation if necessary
8. Commit your changes:

```bash
git commit -am "Add some feature"
```

9. Push to your branch:

```bash
git push origin feature/my-new-feature
```

10. Create a new Pull Request on GitHub

## Pull Request Guidelines

When submitting a pull request:

1. Include tests for any new functionality
2. Update documentation if necessary
3. Follow the existing code style (enforced by StandardRB)
4. Write a clear commit message explaining the change
5. Link to any related issues

## Project Structure

Understanding the project structure will help you contribute more effectively:

```
├── lib/
│   ├── spec_forge/
│   │   ├── attribute/       # Expression types (Faker, Factory, Matcher, etc.)
│   │   ├── cli/             # Command-line interface
│   │   ├── documentation/   # OpenAPI generation
│   │   │   ├── builder/     # Cache, compiler, extractor
│   │   │   ├── document/    # Operation, parameter, response types
│   │   │   └── openapi/     # OpenAPI v3.0 formatters
│   │   ├── forge/           # Core execution engine
│   │   │   ├── actions/     # Step actions (Request, Expect, Store, etc.)
│   │   │   └── runner/      # Validators and reporting
│   │   ├── http/            # HTTP client and request handling
│   │   ├── loader/          # Blueprint loading and step processing
│   │   ├── normalizer/      # YAML normalization logic
│   │   ├── normalizers/     # YAML schema definitions (.yml files)
│   │   └── step/            # Step types (Call, Expect, Source)
│   └── templates/           # Code generation templates
├── spec/
│   ├── factories/           # Test factories
│   ├── fixtures/            # Test fixtures (blueprints, factories, loader)
│   ├── lib/                 # Unit tests (mirrors lib/ structure)
│   └── support/             # Test helpers and shared examples
```

### Key Directories

- **`lib/spec_forge/attribute/`** -- Expression handling (Faker, Factory, Variable, Matcher, etc.)
- **`lib/spec_forge/forge/`** -- Core execution engine, actions, and runner
- **`lib/spec_forge/loader/`** -- Blueprint loading and step processing
- **`lib/spec_forge/normalizers/`** -- YAML schema definitions for validation
- **`lib/spec_forge/documentation/`** -- OpenAPI generation pipeline

## Testing

Make sure your changes pass all existing tests. Add new tests for:

1. **Bug fixes** -- to prevent regression
2. **New features** -- to ensure correct behavior
3. **Edge cases** -- to handle unexpected scenarios

### Test Organization

- **Unit tests** (`spec/lib/`) -- Test individual classes, mirrors `lib/` structure
- **Fixtures** (`spec/fixtures/`) -- YAML files for testing normalization and loading

## Getting Started With Development

1. Clone the repository:

```bash
git clone https://github.com/itsthedevman/spec_forge.git
cd spec_forge
```

2. Install dependencies:

```bash
bundle install
```

3. Run the tests:

```bash
bundle exec rspec
```

4. Start coding!

## Code Style

SpecForge uses [StandardRB](https://github.com/standardrb/standard) for code formatting:

```bash
bundle exec standardrb        # Check for violations
bundle exec standardrb --fix  # Auto-fix violations
```

## Contact

If you have questions about contributing, feel free to:

- Open an issue on GitHub
- Reach out to the maintainer: [bryan@itsthedevman.com](mailto:bryan@itsthedevman.com)

## Future Development

For the latest development priorities and feature ideas, check out our [GitHub Project](https://github.com/itsthedevman/spec_forge/projects?query=is%3Aopen). Have a feature request? Open an issue on GitHub!
