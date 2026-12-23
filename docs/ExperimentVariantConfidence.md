# TalonOne::ExperimentVariantConfidence

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **variant_id** | **Integer** | The ID of the variant. |  |
| **order** | **Integer** | The position of this variant in the experiment. Always ≥ 1 since the baseline variant (&#x60;order: 0&#x60;) is excluded from this array. |  |
| **confidence** | [**ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | The statistical confidence of this variant&#39;s performance relative to the baseline variant (&#x60;order: 0&#x60;). |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ExperimentVariantConfidence.new(
  variant_id: 2,
  order: 1,
  confidence: null
)
```

