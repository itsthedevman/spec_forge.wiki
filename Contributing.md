# Contributing to SpecForge

Thank you for considering contributing to SpecForge! This guide explains how to contribute to the project effectively.

## Code of Conduct

This project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms.

## Ways to Contribute

There are many ways to contribute to SpecForge:

1. **Report bugs**: If you find a bug, please open an issue on GitHub
2. **Suggest features**: If you have an idea for a new feature, open an issue
3. **Improve documentation**: Help improve the documentation
4. **Submit code**: Fix bugs or implement new features

## Development Process

1. Fork the repository
2. Clone your fork to your local machine
3. Create a branch for your changes:

```bash
git checkout -b feature/my-new-feature
```

4. Make your changes, adding tests for any new functionality
5. Run the tests to make sure everything passes:

```bash
bin/rspec # Unit tests
cd spec/integrations && bin/test # Integration tests
```

6. Update documentation if necessary
7. Commit your changes:

```bash
git commit -am 'Add some feature'
```

8. Push to your branch:

```bash
git push origin feature/my-new-feature
```

9. Create a new Pull Request on GitHub

## Pull Request Guidelines

When submitting a pull request:

1. Include tests for any new functionality
2. Update documentation if necessary
3. Follow the existing code style and formatting
4. Write a clear commit message explaining the change
5. Link to any related issues

## Project Structure

Understanding the project structure will help you contribute more effectively:

```
├── bin/                     # Executable scripts
├── lib/                     # Core code
│   ├── spec_forge/          # Main functionality
│   │   ├── attribute/       # Attribute handling and types
│   │   ├── cli/             # Command-line interface
│   │   ├── http/            # HTTP client
│   │   ├── normalizer/      # YAML normalization
│   │   └── spec/            # Spec handling
│   ├── templates/           # Code generation templates
│   └── spec_forge.rb        # Main entry point
├── spec/                    # Tests
│   ├── factories/           # Test factories
│   ├── integration/         # Integration test environment
│   │   ├── app/             # Rails 8 test application
│   │   ├── config/          # Rails config
│   │   ├── db/              # Database files
│   │   ├── spec_forge/      # SpecForge integration tests
│   ├── lib/                 # Unit tests
│   │   └── spec_forge/      # Tests mirroring lib structure
│   └── support/             # Test support files
└── spec_forge/              # Example implementation
    ├── factories/           # Example factories
    ├── forge_helper.rb      # Example configuration
    └── specs/               # Example specs
```

## Current Roadmap

If you're looking for ways to contribute, check the project's current roadmap:

- [ ] Negated matchers: `matcher.not`
- [ ] `create_list/build_list` factory strategies
- [ ] `transform.map` support
- [ ] XML/HTML response handling
- [ ] OpenAPI generation from tests
- [x] Array support for `json` expectations
- [x] Support for running individual specs
- [x] Improved error handling

Have a feature request? Open an issue on GitHub!

## Testing

Make sure your changes pass all existing tests. Add new tests for:

1. Bug fixes - to prevent regression
2. New features - to ensure correct behavior
3. Edge cases - to handle unexpected scenarios

## Getting Started With Development

1. Clone the repository:

```bash
git clone https://github.com/itsthedevman/spec_forge.git
cd spec_forge
```

2. Install dependencies:

```bash
bin/setup
```

3. Run the tests:

```bash
bin/rspec # Unit tests
cd spec/integrations && bin/test # Integration tests
```

4. Start coding!

## Contact

If you have questions about contributing, feel free to:

- Open an issue on GitHub
- Reach out to the maintainer: [bryan@itsthedevman.com](mailto:bryan@itsthedevman.com)
