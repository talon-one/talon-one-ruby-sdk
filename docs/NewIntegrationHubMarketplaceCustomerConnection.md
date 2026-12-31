# TalonOne::NewIntegrationHubMarketplaceCustomerConnection

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **scoped_config_variable_id** | **String** | The ID of the customer connection type, from &#x60;connection.scopedConfigVariableId&#x60; of a configuration variable. |  |
| **name** | **String** | The name of the customer connection. | [optional] |
| **inputs** | [**Array&lt;IntegrationHubMarketplaceInput&gt;**](IntegrationHubMarketplaceInput.md) | The input values of the connection. OAuth 2.0 connections usually need none. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::NewIntegrationHubMarketplaceCustomerConnection.new(
  scoped_config_variable_id: U2NvcGVkQ29uZmlnVmFyaWFibGU6MTIz,
  name: Klaviyo production,
  inputs: null
)
```

