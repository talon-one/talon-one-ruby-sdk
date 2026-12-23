# TalonOne::ExportJobDestination

## Class instance methods

### `openapi_one_of`

Returns the list of classes defined in oneOf.

#### Example

```ruby
require 'talon_one_sdk'

TalonOne::ExportJobDestination.openapi_one_of
# =>
# [
#   :'ExportJobDestinationFile',
#   :'ExportJobDestinationGCS',
#   :'ExportJobDestinationS3'
# ]
```

### `openapi_discriminator_name`

Returns the discriminator's property name.

#### Example

```ruby
require 'talon_one_sdk'

TalonOne::ExportJobDestination.openapi_discriminator_name
# => :'type'
```

### `openapi_discriminator_name`

Returns the discriminator's mapping.

#### Example

```ruby
require 'talon_one_sdk'

TalonOne::ExportJobDestination.openapi_discriminator_mapping
# =>
# {
#   :'file' => :'ExportJobDestinationFile',
#   :'gcs' => :'ExportJobDestinationGCS',
#   :'s3' => :'ExportJobDestinationS3'
# }
```

### build

Find the appropriate object from the `openapi_one_of` list and casts the data into it.

#### Example

```ruby
require 'talon_one_sdk'

TalonOne::ExportJobDestination.build(data)
# => #<ExportJobDestinationFile:0x00007fdd4aab02a0>

TalonOne::ExportJobDestination.build(data_that_doesnt_match)
# => nil
```

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **data** | **Mixed** | data to be matched against the list of oneOf items |

#### Return type

- `ExportJobDestinationFile`
- `ExportJobDestinationGCS`
- `ExportJobDestinationS3`
- `nil` (if no type matches)

