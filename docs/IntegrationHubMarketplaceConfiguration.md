# TalonOne::IntegrationHubMarketplaceConfiguration

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **instance_id** | **String** | The ID of the configured instance. |  |
| **instance_name** | **String** | The name of the configured instance. |  |
| **integration_id** | **String** | The ID of the integration version that the instance runs. |  |
| **integration_name** | **String** | The name of the integration. |  |
| **pages** | [**Array&lt;IntegrationHubMarketplaceConfigPage&gt;**](IntegrationHubMarketplaceConfigPage.md) | The configuration pages in the order in which they must be completed. |  |
| **config_variables** | [**Array&lt;IntegrationHubMarketplaceConfigVariable&gt;**](IntegrationHubMarketplaceConfigVariable.md) | The configuration variables of the instance, with their definitions and current values. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceConfiguration.new(
  instance_id: SW5zdGFuY2U6MTIz,
  instance_name: Klaviyo,
  integration_id: SW50ZWdyYXRpb246MTIz,
  integration_name: Klaviyo,
  pages: null,
  config_variables: null
)
```

