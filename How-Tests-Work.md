# How Tests Work: Behind the Scenes

This document explains the technical mechanics of how SpecForge converts your YAML tests into executable RSpec tests.

## The Conversion Process

When you write a YAML spec, SpecForge transforms it into an RSpec test structure. For example, this YAML:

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

Becomes this RSpec test structure:

```ruby
RSpec.describe "create_user" do
  describe "POST /users" do
    let(:full_name) { Faker::Name.name }

    subject(:response) do
      post("/users", body: { name: full_name })
    end

    it do
      expect(response.status).to eq(201)

      # For hash responses, each key is checked individually
      expect(response.body).to have_key("name")
      expect(response.body["name"]).to eq(full_name)
    end
  end
end
```

## The Internal Pipeline

1. **Reading YAML**: Files are read from the `spec_forge/specs` directory
2. **Parsing YAML**: Files are parsed and line numbers are extracted for error reporting
3. **Normalizing Structures**: Input data is validated and normalized
4. **Dynamic Resolution**: Dynamic attributes are resolved based on their type
   - `Literal` attributes are used as-is
   - `Faker` attributes generate random data
   - `Factory` attributes create test objects
   - `Variable` attributes are looked up in the context
   - `Store` attributes reference previous test results
   - `Transform` attributes manipulate other attributes
   - `Matcher` attributes become RSpec matchers
5. **RSpec Definition**: Specs are defined as RSpec examples
6. **RSpec Execution**: RSpec runs the test suite

## JSON Response Validation

SpecForge validates JSON responses in a way that provides precise error messages:

```ruby
# First check the response body has the right type
expect(response.body).to match_json_class

# For hash responses, check each key individually
match_json.each do |key, matcher|
  expect(response.body).to have_key(key)  # Verify the key exists
  expect(response.body[key]).to matcher    # Verify the value matches
end

# For non-hash responses (like arrays)
expect(response.body).to match_json
```

This key-by-key approach for hashes provides more specific error messages when tests fail. Instead of a generic "hash didn't include expected values" message, you'll see exactly which key had the wrong value.

## Debugging

SpecForge includes powerful debugging capabilities to help diagnose test failures. Use `debug: true` at the spec or expectation level to trigger debugging:

```yaml
get_user:
  debug: true  # Debug all expectations in this spec
```

For detailed information about debugging techniques, available variables, and common troubleshooting scenarios, see the [Debugging Guide](Debugging.md).

## Error Handling

SpecForge puts significant effort into providing helpful error messages:

1. **Line Numbers**: Every spec and expectation is tracked with file and line number
2. **Backtrace Formatting**: Errors include the location in your YAML file
3. **Structure Validation**: Data structure errors show exactly which field has issues
4. **Dynamic Resolution Errors**: Variable resolution errors show the chain that failed
5. **Test Failure Details**: When tests fail, you see precisely which field or constraint failed

These detailed error messages help pinpoint exactly where and why something failed in the test pipeline.
