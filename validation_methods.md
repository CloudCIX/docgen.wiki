# Validation Methods
Compared to View Methods, the docstrings for Controller validation methods are fairly simple.
The docstrings for the `validate_{field}` methods in a Create or Update Controller will be parsed and used to build input schemas for a Service.

The docstring for `validate_{field}` specifies the information about the `{field}` to put into the input schema

The docstring has two required keys (except in certain circumstances, see below);
- `description`
    - The description of what the input parameter is for and should be
- `type`
    - The type of the parameter
    - NOTE: `int` type in Python is `integer` in the docstring

There is also the optional key `required`, which should only ever be in a docstring of a validation method for an optional field, where it should be `required: false`.
The default for required is true, and therefore we don't have to specify the key for required input fields.

## Error Checking
The tool checks that a validation method is present for every field in `Meta.validation_order` (which should be the case regardless of documentation).

The tool will also ensure that a docstring is present for each validation method, and that both the `description` and `type` keys are present

## Example (`Membership.AddressCreateController.validate_member_id`)
```yaml
description: The id of the Member that will own the Address
type: integer
```

## Style
Keys should be ordered `description` -> `type` -> `required` in the validation method docstrings

## Generative `validate_` methods
In certain applications, usually IAAS, validation methods are added to Controllers but the field is not expected to be sent.
Instead, these "generation" methods are used to generate data for the object being constructed.
For example, VMCreateController has a `validate_server_id` method that doesn't read a `server_id` from the User, but generates a `server_id` value by checking the klinavicius vectors of Servers in a region.

In these cases, we do not want to have these fields render into the input schema in the documentation.
To avoid this, we add the `generative` flag to the docstring.

```python
"""
description: The ID of the Server to attach the VM instance to when Robot builds it
generative: true
"""
```

This flag will default to false, and when true, will not add the field to the input schema when generating documentation.