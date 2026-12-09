# TalonOne::ListExportJobs

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_result_size** | **Integer** | The total number of items. | [optional] |
| **has_more** | **Boolean** |  | [optional] |
| **data** | [**Array&lt;ExportJob&gt;**](ExportJob.md) |  |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ListExportJobs.new(
  total_result_size: 1,
  has_more: null,
  data: null
)
```

