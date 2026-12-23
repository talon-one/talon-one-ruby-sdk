# TalonOne::ExperimentConfidenceTimelineDataPoint

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Time** | The date-time this data point represents. |  |
| **confidence** | [**ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | **Deprecated.** Use &#x60;variantConfidences&#x60; instead. Still returned for backwards compatibility, but only covers the baseline variant and the first test variant. Confidence for any other variants is not included. |  |
| **variant_confidences** | [**Array&lt;ExperimentVariantConfidence&gt;**](ExperimentVariantConfidence.md) | Per-variant confidence relative to the baseline variant (&#x60;order: 0&#x60;), with one entry per test variant. Empty until there is sufficient data for all test variants. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ExperimentConfidenceTimelineDataPoint.new(
  date: 2024-01-15T00:00:00+07:00,
  confidence: null,
  variant_confidences: null
)
```

