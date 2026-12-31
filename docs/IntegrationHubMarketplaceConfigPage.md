# TalonOne::IntegrationHubMarketplaceConfigPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | The name of the configuration page. |  |
| **tagline** | **String** | The subtitle of the configuration page. | [optional] |
| **elements** | [**Array&lt;IntegrationHubMarketplaceConfigPageElement&gt;**](IntegrationHubMarketplaceConfigPageElement.md) | The elements of the page in display order. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceConfigPage.new(
  name: Connect Klaviyo,
  tagline: Authorize Talon.One to access your Klaviyo account.,
  elements: null
)
```

