# TalonOne::NewIntegrationHubJob

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | The type of integration hub job. |  |
| **batch_size** | **Integer** | The number of events processed per batch. | [optional][default to 1000] |
| **params** | [**IntegrationHubExpiringPointsJobParams**](IntegrationHubExpiringPointsJobParams.md) |  |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::NewIntegrationHubJob.new(
  type: expiring_points,
  batch_size: 1000,
  params: null
)
```

