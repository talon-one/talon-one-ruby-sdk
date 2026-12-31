# TalonOne::AchievementProgressWithDefinition

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | The status of the customer&#39;s progress in the achievement:  - &#x60;inprogress&#x60;: The customer has started the achievement and has not yet   reached the target. - &#x60;completed&#x60;: The customer has reached the target. - &#x60;expired&#x60;: The period ended before the customer reached the target. - &#x60;not_started&#x60;: The customer has not started the achievement yet, or the previous period of a recurring achievement has ended and they have not made progress in the new period yet.  |  |
| **progress** | **Float** | The current progress of the customer in the achievement. |  |
| **start_date** | **Time** | Timestamp at which the customer started the achievement. | [optional] |
| **completion_date** | **Time** | Timestamp at which point the customer completed the achievement. | [optional] |
| **end_date** | **Time** | Timestamp at which point the achievement ends and resets for the customer. | [optional] |
| **achievement_id** | **Integer** | The internal ID of the achievement. |  |
| **name** | **String** | The internal name of the achievement used in API requests.  |  |
| **title** | **String** | The display name of the achievement in the Campaign Manager. |  |
| **description** | **String** | The description of the achievement in the Campaign Manager. |  |
| **campaign_id** | **Integer** | This property is **deprecated**. Use &#x60;campaignIds&#x60; (Integration API) or &#x60;referencedByCampaigns&#x60; (Management API) instead. This field contains the first campaign ID from the related &#x60;campaignIds&#x60;, and is omitted when &#x60;campaignIds&#x60; is empty. | [optional] |
| **campaign_ids** | **Array&lt;Integer&gt;** | The IDs of the campaigns that reference this achievement, in ascending order. |  |
| **referenced_by_campaigns** | [**Array&lt;CampaignReference&gt;**](CampaignReference.md) | The campaigns that reference this achievement, in ascending order of their &#x60;id&#x60;. |  |
| **target** | **Float** | The required number of actions or the transactional milestone to complete the achievement. | [optional] |
| **achievement_period** | **String** | The relative duration after which the achievement ends and resets for a particular customer profile. This property is omitted for on-completion achievements which have no specified period.  The period is a positive real number followed by one letter indicating the time unit, and an optional rounding suffix.  Examples: &#x60;30s&#x60;, &#x60;40m&#x60;, &#x60;1h&#x60;, &#x60;5D&#x60;, &#x60;7W&#x60;, &#x60;10M&#x60;, &#x60;15Y&#x60;, &#x60;30D_D&#x60;, &#x60;1W_U&#x60;.  The letters indicate the following time units:  - &#x60;s&#x60;: Seconds.  - &#x60;m&#x60;: Minutes.  - &#x60;h&#x60;: Hours.  - &#x60;D&#x60;: Days.  - &#x60;W&#x60;: Weeks.  - &#x60;M&#x60;: Months.  - &#x60;Y&#x60;: Years.  If a suffix is present, it indicates the following rounding:  - &#x60;_D&#x60;: Rounds down, to the start of the day. It applies to days only. For example, &#x60;30D_D&#x60; ends at the start of the day, 30 days after the customer starts the achievement.  - &#x60;_U&#x60;: Rounds up, to the end of the day, week, month or year. It applies to days, weeks, months and years. For example, &#x60;1W_U&#x60; ends at the end of the week in which the one-week period would end.  | [optional] |
| **achievement_recurrence_policy** | **String** | The policy that determines if and how the achievement recurs. - &#x60;no_recurrence&#x60;: The achievement can be completed only once. - &#x60;on_expiration&#x60;: The achievement resets after it expires and becomes available again. - &#x60;on_completion&#x60;: When the customer progress status reaches &#x60;completed&#x60;, the achievement resets and becomes available again.  |  |
| **achievement_activation_policy** | **String** | The policy that determines how the achievement starts, ends, or resets. - &#x60;user_action&#x60;: The achievement ends or resets relative to when the customer started the achievement. - &#x60;fixed_schedule&#x60;: The achievement starts, ends, or resets for all customers following a fixed schedule.  |  |
| **achievement_fixed_start_date** | **Time** | The achievement&#39;s start date when &#x60;achievementActivationPolicy&#x60; is equal to &#x60;fixed_schedule&#x60;.  **Note:** It is an RFC3339 timestamp string.  | [optional] |
| **achievement_end_date** | **Time** | The achievement&#39;s end date. If defined, customers cannot participate in the achievement after this date.  **Note:** It is an RFC3339 timestamp string.  | [optional] |
| **achievement_allow_rollback_after_completion** | **Boolean** | When &#x60;true&#x60;, customer progress can be rolled back in completed achievements. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::AchievementProgressWithDefinition.new(
  status: completed,
  progress: 10,
  start_date: 2024-01-01T15:04:05Z07:00,
  completion_date: 2024-01-15T15:04:05Z07:00,
  end_date: 2024-02-01T15:04:05Z07:00,
  achievement_id: 3,
  name: FreeCoffee10Orders,
  title: 50% off on 50th purchase.,
  description: 50% off for every 50th purchase in a year.,
  campaign_id: 3,
  campaign_ids: [1, 14, 27],
  referenced_by_campaigns: null,
  target: 10,
  achievement_period: 1W,
  achievement_recurrence_policy: no_recurrence,
  achievement_activation_policy: fixed_schedule,
  achievement_fixed_start_date: 2024-01-15T15:04:05Z07:00,
  achievement_end_date: 2024-02-15T15:04:05Z07:00,
  achievement_allow_rollback_after_completion: false
)
```

