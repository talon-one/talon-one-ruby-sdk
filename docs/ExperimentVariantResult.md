# TalonOne::ExperimentVariantResult

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **variant_id** | **Integer** | The ID of the variant. | [optional] |
| **variant_name** | **String** | The name of the variant. | [optional] |
| **variant_weight** | **Integer** | The weight of the variant. | [optional] |
| **order** | **Integer** | The position of this variant in the experiment. The variant with &#x60;order: 0&#x60; is the baseline (primary) variant. | [optional] |
| **is_winner** | **Boolean** | Calculated flag if the variant is the winner. | [optional] |
| **confidence** | [**ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | The statistical confidence of this variant&#39;s performance relative to the baseline variant (&#x60;order: 0&#x60;). Absent for the baseline variant itself. | [optional] |
| **total_revenue** | **Float** | The total, pre-discount value of all items purchased in a customer session. | [optional] |
| **sessions_count** | **Float** | The number of all closed sessions. | [optional] |
| **avg_items_per_session** | **Float** | The number of items from sessions divided by the number of sessions. | [optional] |
| **avg_session_value** | **Float** | The gross average order value (AOV), calculated by dividing the revenue value by the number of sessions. | [optional] |
| **avg_discounted_session_value** | **Float** | The net average order value (AOV), calculated by dividing the discounted revenue value by the number of sessions. | [optional] |
| **total_discounts** | **Float** | The total value of discounts given for cart items in sessions. | [optional] |
| **coupons_count** | **Float** | The number of times a coupon was successfully redeemed in sessions. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ExperimentVariantResult.new(
  variant_id: 1,
  variant_name: Variant A,
  variant_weight: 50,
  order: 0,
  is_winner: true,
  confidence: null,
  total_revenue: 100,
  sessions_count: 100,
  avg_items_per_session: 100,
  avg_session_value: 100,
  avg_discounted_session_value: 100,
  total_discounts: 10,
  coupons_count: 12
)
```

