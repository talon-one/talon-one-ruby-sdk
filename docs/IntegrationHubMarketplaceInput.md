# TalonOne::IntegrationHubMarketplaceInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | The name of the input. |  |
| **value** | **String** | The value of the input. Secret values are never returned. When saving, an empty value keeps the stored value. | [optional] |
| **has_value** | **Boolean** | Indicates whether the input has a stored value, including secret values that are not returned. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceInput.new(
  name: apiKey,
  value: pk_live_123,
  has_value: true
)
```

