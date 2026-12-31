# TalonOne::IntegrationHubMarketplaceCustomerConnection

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | The ID of the customer connection. |  |
| **name** | **String** | The name of the customer connection. |  |
| **scoped_config_variable_id** | **String** | The ID of the customer connection type. |  |
| **scoped_config_variable_key** | **String** | The name of the customer connection type. | [optional] |
| **status** | **String** | The status of an OAuth 2.0 connection, for example &#x60;PENDING&#x60; or &#x60;ACTIVE&#x60;. | [optional] |
| **authorize_url** | **String** | The URL to open to authorize an OAuth 2.0 connection. | [optional] |
| **inputs** | [**Array&lt;IntegrationHubMarketplaceInput&gt;**](IntegrationHubMarketplaceInput.md) | The current values of the inputs of the connection. Secret values are never returned. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceCustomerConnection.new(
  id: Q3VzdG9tZXJDb25maWdWYXJpYWJsZToxMjM&#x3D;,
  name: Klaviyo production,
  scoped_config_variable_id: U2NvcGVkQ29uZmlnVmFyaWFibGU6MTIz,
  scoped_config_variable_key: Klaviyo Connection,
  status: PENDING,
  authorize_url: https://hub.talon.farm/oauth2/authorize?state&#x3D;abc,
  inputs: null
)
```

