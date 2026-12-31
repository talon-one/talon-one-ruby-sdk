# TalonOne::IntegrationHubMarketplaceConnection

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **key** | **String** | The key of the connection type. |  |
| **label** | **String** | The label of the connection type. |  |
| **oauth2_type** | **String** | The OAuth 2.0 grant type. Absent for connections that do not use OAuth 2.0. | [optional] |
| **inputs** | [**Array&lt;IntegrationHubMarketplaceConnectionInput&gt;**](IntegrationHubMarketplaceConnectionInput.md) | The inputs that the user fills in for the connection. |  |
| **scoped_config_variable_id** | **String** | The ID of the customer connection type. Set when the configuration variable takes a customer connection, which the customer creates once and links to any number of instances with &#x60;customerConnectionId&#x60;. | [optional] |
| **scope** | **String** | The scope of a customer connection type, for example &#x60;CUSTOMER&#x60;. | [optional] |
| **managed_by** | **String** | Who manages the connections of a customer connection type, for example &#x60;CUSTOMER&#x60; or &#x60;ORG&#x60;. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceConnection.new(
  key: klaviyo-oauth,
  label: Klaviyo OAuth 2.0,
  oauth2_type: AUTHORIZATION_CODE,
  inputs: null,
  scoped_config_variable_id: U2NvcGVkQ29uZmlnVmFyaWFibGU6MTIz,
  scope: CUSTOMER,
  managed_by: CUSTOMER
)
```

