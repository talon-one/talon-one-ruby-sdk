# TalonOne::ListExportJobLogs

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_result_size** | **Integer** | The total number of items. | [optional] |
| **has_more** | **Boolean** |  | [optional] |
| **data** | [**Array&lt;ExportJobLog&gt;**](ExportJobLog.md) |  |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ListExportJobLogs.new(
  total_result_size: 1,
  has_more: null,
  data: null
)
```

