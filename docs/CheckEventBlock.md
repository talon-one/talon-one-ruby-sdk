# TalonOne::CheckEventBlock

## Class instance methods

### `openapi_one_of`

Returns the list of classes defined in oneOf.

#### Example

```ruby
require 'talon_one_sdk'

TalonOne::CheckEventBlock.openapi_one_of
# =>
# [
#   :'ConnectedToSessionCheckEventBlock',
#   :'OfTypeCheckEventBlock'
# ]
```

### `openapi_discriminator_name`

Returns the discriminator's property name.

#### Example

```ruby
require 'talon_one_sdk'

TalonOne::CheckEventBlock.openapi_discriminator_name
# => :'operator'
```

### `openapi_discriminator_name`

Returns the discriminator's mapping.

#### Example

```ruby
require 'talon_one_sdk'

TalonOne::CheckEventBlock.openapi_discriminator_mapping
# =>
# {
#   :'connectedToSession' => :'ConnectedToSessionCheckEventBlock',
#   :'ofType' => :'OfTypeCheckEventBlock'
# }
```

### build

Find the appropriate object from the `openapi_one_of` list and casts the data into it.

#### Example

```ruby
require 'talon_one_sdk'

TalonOne::CheckEventBlock.build(data)
# => #<ConnectedToSessionCheckEventBlock:0x00007fdd4aab02a0>

TalonOne::CheckEventBlock.build(data_that_doesnt_match)
# => nil
```

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **data** | **Mixed** | data to be matched against the list of oneOf items |

#### Return type

- `ConnectedToSessionCheckEventBlock`
- `OfTypeCheckEventBlock`
- `nil` (if no type matches)

