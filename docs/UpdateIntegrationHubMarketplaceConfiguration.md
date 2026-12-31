# TalonOne::UpdateIntegrationHubMarketplaceConfiguration

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **config_variables** | [**Array&lt;IntegrationHubMarketplaceConfigVariableValue&gt;**](IntegrationHubMarketplaceConfigVariableValue.md) | The configuration variable values to save. Variables that are not listed keep their values. |  |
| **complete** | **Boolean** | Indicates whether this is the last configuration page, so the configuration is complete. | [optional][default to false] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::UpdateIntegrationHubMarketplaceConfiguration.new(
  config_variables: null,
  complete: false
)
```

