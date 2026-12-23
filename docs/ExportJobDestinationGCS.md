# TalonOne::ExportJobDestinationGCS

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Identifies a Google Cloud Storage destination. |  |
| **compression** | [**ExportJobDestinationCompression**](ExportJobDestinationCompression.md) |  | [optional][default to &#39;none&#39;] |
| **bucket** | **String** | Google Cloud Storage bucket where the export is written. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ExportJobDestinationGCS.new(
  type: null,
  compression: null,
  bucket: acme-exports
)
```

