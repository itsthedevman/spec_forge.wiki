# How Tests Work

Understanding how SpecForge processes your YAML specs can help you write more effective tests and debug issues when they arise.

## The Conversion Process

When you write a YAML spec, SpecForge converts it into an RSpec test structure. For example, this YAML:

```yaml
create_user:
  path: /users
  method: POST
  variables:
    full_name: faker.name.name
  body:
    name: variables.full_name
  expectations:
  - expect:
      status: 201
      json:
        name: variables.full_name
```

Becomes this RSpec test:

```ruby
RSpec.describe "create_user" do
  describe "POST /users" do
    let(:full_name) { Faker::Name.name }

    let!(:expected_status) { 201 }
    let!(:expected_json) do
      {
        name: eq(full_name)
      }
    end

    subject(:response) do
      post("/users", body: { name: full_name })
    end

    it do
      expect(response.status).to eq(expected_status)
      expect(response.body).to include(expected_json)
    end
  end
end
```

## The Testing Flow

1. **Configuration Loading**: SpecForge loads global configuration from `forge_helper.rb`
2. **Factory Loading**: YAML files are loaded from the `factories/` directory
3. **Spec Loading**: YAML files are loaded from the `specs/` directory
4. **Variable Resolution**: Variables are resolved for each expectation
5. **Request Execution**: HTTP requests are made to the API
6. **Response Validation**: The response is validated against expectations
7. **Reporting**: Test results are reported through RSpec

## Deep Dive: Variables

Variables are resolved in a specific order:

1. Spec-level variables are resolved first
2. Expectation-level variables are resolved, with access to spec-level variables
3. References to other variables are resolved recursively

## Deep Dive: Matchers

When validating responses, SpecForge converts your expectations into RSpec matchers:

1. Hash values become equality matchers unless they use a special syntax
2. Regular expressions become regex matchers
3. Namespaced values (`be.true`, `kind_of.string`) become their corresponding RSpec matchers
4. Hash matching is flexible by default (uses `include` matcher)
5. Array matching is strict by default (uses `contain_exactly` matcher)

## Debugging Tests

When tests fail, SpecForge shows detailed failure messages that help you understand what went wrong:

```
Failures:

  1) show_user GET /users/{id} is expected to eq 403
     Failure/Error: expect(response.status).to eq(expected_status)

       expected: 403
            got: 404

       (compared using ==)
```

For deeper insight, use the `debug: true` option to pause test execution and inspect the state:

```yaml
get_user:
  debug: true  # Debug all expectations in this spec
  path: /users/1
  expectations:
  - expect:
      status: 200
  - debug: true  # Or debug just this specific expectation
    expect:
      status: 404
```

When debugging is triggered, you'll have access to these inspection variables (depending on your configured debug handler):

- `expectation` - Current expectation being validated
- `variables` - Resolved variables for the current expectation
- `request` - Request details (url, method, headers, etc.)
- `response` - Full response including headers, status, and parsed body
- `expected_status` - Expected HTTP status code
- `expected_json` - Expected JSON structure with matchers
- `expected_json_class` - Expected JSON class

You can also call `self` to see the entire context as a hash.

> **Note**: To use breakpoints, you'll need to configure a debug handler in your `forge_helper.rb`. For example, if you have the 'pry' gem installed:
>
> ```ruby
> SpecForge.configure do |config|
>   # This block has access to all inspection variables listed above
>   config.on_debug { binding.pry }  # or use any other breakpoint tool you prefer
> end
> ```

The `debug` option can be placed at different levels:
- At the spec level - Applies to all expectations in the spec
- At the expectation level - Applies only to that specific expectation

You can use `breakpoint` or `pry` as aliases for `debug` if you prefer.

## RSpec Integration

SpecForge integrates with RSpec, allowing you to use RSpec's features:

- Custom matchers
- Before/after hooks
- Around blocks
- Shared contexts

This integration means you can extend SpecForge with your existing test infrastructure.
