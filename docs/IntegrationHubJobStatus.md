# TalonOne::IntegrationHubJobStatus

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | The status of the job. |  |
| **event_count** | **Integer** | The number of events the job emitted. Only set when &#x60;status&#x60; is &#x60;done&#x60;, and &#x60;0&#x60; when the job found no events.  | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubJobStatus.new(
  status: in_progress,
  event_count: 250
)
```

