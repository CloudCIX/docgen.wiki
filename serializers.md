# Serializers
Docstrings in Serializers are used to generate the output schema for a Model.

The docstring for the serializer should be a YAML dictionary with the keys as the name of each of the fields in the Serializer, and the values being dictionaries with the following required keys;

- `description`: A brief description of what the field is for
- `type`: The data type of the field

## `$ref`
For nested Serializers, instead of rewriting the datatype information for the nested Serializer, you can simply have the `$ref` key pointing to `#/components/schemas/ModelName` instead of the above two keys. 

## Error Checking
When parsing a Serializer, the tool will check that every field in the docstring is defined in the Serializer, and that every field in the Serializer is defined in the docstring. If there are any fields present in one and not the other, an error will appear in the output at the end of generation.

Also, the tool will check that either `$ref` or `description` and `type` are defined for each field.

## A Note on Backwards Compatibility
Sometimes, we need to have fields that are backwards compatible with our old API to keep stuff running without much changes. These fields can be skipped from being defined in the docstring, as long as the field itself has a name that begins with `old_`.

Any field in the serializer whose name begins with `old_` will be ignored from error handling

## Example (`Membership.AddressSerializer`)
```yaml
address1:
    description: The first line of the geographic address of the Address
    type: string
address2:
    description: The second line of the geographic address of the Address
    type: string
address3:
    description: The third line of the geographic address of the Address
    type: string
billing_address_id:
    description: The id of the Address that receives bills for the Address
    type: integer
city:
    description: The city in which the Address is located
    type: string
country:
    $ref: '#/components/schemas/Country'
currency:
    $ref: '#/components/schemas/Currency'
email:
    description: The email address of the Address
    type: string
full_address:
    description: The full geographical address of the Address
    type: string
gln:
    description: The Global Location Number of the Address
    type: string
id:
    description: The id of the Address
    type: integer
language:
    $ref: '#/components/schemas/Language'
link:
    $ref: '#/components/schemas/AddressLink'
linked:
    description: A flag stating whether the requesting User's Address is linked to this one
    type: boolean
member:
    $ref: '#/components/schemas/Member'
name:
    description: The name of the Address
    type: string
phones:
    description: An array of named phone numbers used by this Address
    type: array
    items:
        type: object
        properties:
            name:
                type: string
            number:
                type: string
postcode:
    description: The postcode of the geographical address of the Address
    type: string
subdivision:
    $ref: '#/components/schemas/Subdivision'
uri:
    description: The absolute URL of the Address that can be used to perform `Read` and `Update` operations on it
    type: string
vat_number:
    description: The vat number of the Address
    type: string
website:
    description: The website of the Address
    type: string
```

# Style
Keys should be in the order `description` -> `type`