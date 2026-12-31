# TalonOne::IntegrationHubMarketplaceConnectionInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **key** | **String** | The key of the input. |  |
| **label** | **String** | The label of the input. |  |
| **type** | **String** | The type of the input, for example &#x60;string&#x60; or &#x60;password&#x60;. |  |
| **required** | **Boolean** | Indicates whether the input is required. |  |
| **default** | **String** | The default value of the input. | [optional] |
| **placeholder** | **String** | The placeholder of the input. | [optional] |
| **comments** | **String** | The help text of the input. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceConnectionInput.new(
  key: apiKey,
  label: API key,
  type: password,
  required: true,
  default: https://a.klaviyo.com,
  placeholder: pk_live_...,
  comments: Create a private API key in your Klaviyo account settings.
)
```

