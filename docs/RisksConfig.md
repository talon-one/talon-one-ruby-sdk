# TalonOne::RisksConfig

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **retention_period_days** | **Integer** | The number of days detected risks are retained before the daily cleanup removes them. Configured per deployment via environment settings, in hours. The value must be a positive multiple of 24.  |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::RisksConfig.new(
  retention_period_days: 30
)
```

