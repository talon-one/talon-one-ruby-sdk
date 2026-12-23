# TalonOne::IntegrationHubExpiringPointsJobParams

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **loyalty_program_id** | **Integer** | The ID of the loyalty program the job runs for. |  |
| **subledger_id** | **String** | The ID of the subledger the job runs for. When not set, the job runs for all subledgers. An empty string selects the main ledger.  | [optional] |
| **minimum_points** | **Float** | Only ledger entries with more than this number of points are included. Defaults to 0.  | [optional][default to 0] |
| **after** | **Time** | The exclusive lower bound of the event window. |  |
| **before** | **Time** | The inclusive upper bound of the event window. Must be later than &#x60;after&#x60;.  |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubExpiringPointsJobParams.new(
  loyalty_program_id: 12,
  subledger_id: subledger1,
  minimum_points: 100,
  after: 2026-12-01T00:00:00Z,
  before: 2026-12-31T23:59:59Z
)
```

