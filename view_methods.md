# View Methods
The individual view methods make up the HTTP methods that are allowed to be sent to a URL.
In the OpenAPI spec these are known as *operations*.

*NOTE: PATCH methods copy docstrings from PUT to make life easier and prevent duplication*

The following keys are required to be in every view method docstring;

- `summary`
    - A brief summary of the operation and what it does.
    - Appears next to the HTTP method and URL at the top of an operation's dropdown.
- `description`
    - A (multi-line) string giving more description to the operation
    - Can include some extra details on the Model involved in the operation if it is not specified anywhere else
        - This is usually done on the list method as it is the first one in a group.
        - See `Membership.Department.List` for an example
- `responses`
    - A dictionary of response codes to their details
    - The details is also a dictionary and allows for 2 keys; `description` and `content`
        - `description` is a little message explaining what the response code means
        - `content` is used to override the return schema (see `Membership.Auth.post`)
        - If one of these keys are left out, they will have defaults added in the documentation
        - To avoid this behaviour, setting the value of the key to `none` will have the key removed from the output entirely
    - You can also do `400: {}` to use all of the default information
    - NOTE: response `401` is automatically added by default and does not have to be specified

If the URL for the view has parameters in the path, you must also include the `path_params` key which is a mapping of path parameters to their details. Omitting path parameters will cause the interpreter to raise an Error.

There are some optional keys that can also be added;

- `controller`
    - View methods follow a pattern for searching for their Controller; remove 'Collection' and 'Resource' from the view class name and search for the Controller for the method and Service. If it doesn't exist, controller parsing is skipped
    - However, in certain circumstances (i.e. `Membership.Notification.list`), the Controller used for the view does not follow this pattern (it uses `UserListController`)
    - The `controller` key allows to overwrite the name of the controller used for a method

## Error Checking
- *path_params*
    - The tool will check to ensure that all params in the url are defined in the docstring, and also that all params defined in the docstring are present in the URL to avoid extra unnecessary information and / or typos
- *necessary keys*
    - The tool will check to ensure that `summary`, `description` and `responses` are present in the docstring

## Examples

### Membership.Auth.post
```yaml
summary: Validate a User's credentials and generate a token if a valid api_key is sent.

description: |
    If the user just sends an email and password, this service will attempt to authenticate them, returning a
    200 if the details are valid, and a 400 otherwise.

    If the user also sends an api_key, after validating the email and password, this service will attempt to
    create a token for the User with the specified email in the Member with the specified API key.
    This will return either a 201 if successful, or a 400 otherwise.

responses:
    # 401 will always be added
    200:
        description: Sent email and password are valid
        # Putting content: none will overwrite the default and have no content
        content: none
    201:
        description: A token was successfully created
        # This view doesn't follow the Resource pattern
        content:
            application/json:
                schema:
                    $ref: '#/components/schemas/Auth'
    # Putting {} here means it will be completely populated with the defaults
    400: {}

# Disable security on this method
security: []
```


### Membership.Notification.list
```yaml
summary: Check what Users are to receive Notifications

description: |
    Given an Address id and a Transaction Type id, retrieve a list of Users that are in the specified Address
    who will receive Notifications for Transactions of the specified Type.

    The list can also be filtered and ordered by the details of the Users.

# Overwrite the default Controller
controller: UserListController

path_params:
    address_id:
        type: integer
        description: The id of the Address to find Users in
    transaction_type_id:
        type: integer
        description: The id of the Transaction Type to find Notifications for

responses:
    200:
        description: A list of Users who are set up to receive the specified Notifications
        # The content doesn't follow the pattern (NotificationList) so we can overwrite it
        content:
            application/json:
                schema:
                    $ref: '#/components/schemas/UserList'
```

## Style
Keys should be in alphabetical order except for `summary`, which should be the first key in the docstring