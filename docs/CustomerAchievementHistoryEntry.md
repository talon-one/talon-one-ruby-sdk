# TalonOne::CustomerAchievementHistoryEntry

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | The status of the customer&#39;s progress in the achievement:  - &#x60;inprogress&#x60;: The customer has started the achievement and has not yet   reached the target. - &#x60;completed&#x60;: The customer has reached the target. - &#x60;expired&#x60;: The period ended before the customer reached the target. - &#x60;not_started&#x60;: The customer has not started the achievement yet, or the previous period of a recurring achievement has ended and they have not made progress in the new period yet.  |  |
| **progress** | **Float** | The current progress of the customer in the achievement. |  |
| **start_date** | **Time** | Timestamp at which the customer started the achievement. | [optional] |
| **completion_date** | **Time** | Timestamp at which point the customer completed the achievement. | [optional] |
| **end_date** | **Time** | Timestamp at which point the achievement ends and resets for the customer. | [optional] |
| **progress_tracker_id** | **Integer** | The ID of the customer&#39;s progress tracker for this achievement. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::CustomerAchievementHistoryEntry.new(
  status: completed,
  progress: 10,
  start_date: 2024-01-01T15:04:05Z07:00,
  completion_date: 2024-01-15T15:04:05Z07:00,
  end_date: 2024-02-01T15:04:05Z07:00,
  progress_tracker_id: 42
)
```

