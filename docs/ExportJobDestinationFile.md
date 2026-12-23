# TalonOne::ExportJobDestinationFile

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Identifies a local file destination. |  |
| **compression** | [**ExportJobDestinationCompression**](ExportJobDestinationCompression.md) |  | [optional][default to &#39;none&#39;] |
| **path** | **String** | Directory on the exporter host where the file is written. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ExportJobDestinationFile.new(
  type: null,
  compression: null,
  path: exports/loyalty
)
```

