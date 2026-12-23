# TalonOne::ExportJobDestinationS3

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Identifies an Amazon S3 destination. |  |
| **compression** | [**ExportJobDestinationCompression**](ExportJobDestinationCompression.md) |  | [optional][default to &#39;none&#39;] |
| **bucket** | **String** | Amazon S3 bucket where the export is written. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ExportJobDestinationS3.new(
  type: null,
  compression: null,
  bucket: client-exports
)
```

