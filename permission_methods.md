# Permission Methods
Permission method docstrings are used to show what permissions are checked when a User makes a request to a view.

The pattern for the doc string should be as follows;
- A single line stating `The request to <operation> <Model> records is valid if;`
- A [Markdown List](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#lists) of things that are checked in the permission method, using `-` as the list marker
    - Do not indent the list as it will cause the output to break and not look right

The docstring should make proper reference to the requesting User, and use proper capitalization for the models we use (User, Address, Member, etc)

## Error Checking
Given the nature of how these docstrings are written, it's hard to check for a specific structure. 

The tool will try and check that the list is not indented, but this will only work if `-` is used as the list character

## Example (`Membership.permissions.address.create`)
```python
"""
The request to create an Address is valid if;
- The requesting User's Member is self-managed
- The request is creating an Address in either the User's Member or a non self-managed partner Member
"""
```