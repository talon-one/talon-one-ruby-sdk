# TalonOne::IntegrationHubMarketplaceConfigVariable

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | The ID of the instance configuration variable. |  |
| **key** | **String** | The key of the configuration variable, used by page elements and when saving values. |  |
| **data_type** | **String** | The data type of the configuration variable, for example &#x60;STRING&#x60;, &#x60;BOOLEAN&#x60;, &#x60;PICKLIST&#x60; or &#x60;CONNECTION&#x60;. |  |
| **description** | **String** | The help text of the configuration variable. | [optional] |
| **header** | **String** | The heading shown above the configuration variable. | [optional] |
| **default_value** | **String** | The default value of the configuration variable. | [optional] |
| **collection_type** | **String** | The collection type of the configuration variable, if it holds several values. | [optional] |
| **org_only** | **Boolean** | Indicates whether only the organization can set the configuration variable. | [optional] |
| **pick_list** | **Array&lt;String&gt;** | The allowed values of a &#x60;PICKLIST&#x60; configuration variable. | [optional] |
| **meta** | **Object** | Additional display settings of the configuration variable, as defined in the Integration Hub. | [optional] |
| **value** | **String** | The current value of the configuration variable. | [optional] |
| **status** | **String** | The status of a &#x60;CONNECTION&#x60; configuration variable, for example &#x60;PENDING&#x60; or &#x60;ACTIVE&#x60;. | [optional] |
| **authorize_url** | **String** | The URL to open to authorize an OAuth 2.0 connection. | [optional] |
| **inputs** | [**Array&lt;IntegrationHubMarketplaceInput&gt;**](IntegrationHubMarketplaceInput.md) | The current values of the inputs of a &#x60;CONNECTION&#x60; configuration variable. | [optional] |
| **connection** | [**IntegrationHubMarketplaceConnection**](IntegrationHubMarketplaceConnection.md) |  | [optional] |
| **customer_connection_id** | **String** | The ID of the customer connection linked to the configuration variable. | [optional] |
| **data_source_id** | **String** | The ID of the data source that provides the options of the configuration variable. | [optional] |
| **data_source_type** | **String** | The type of content that the data source returns, for example &#x60;picklist&#x60; or &#x60;jsonForm&#x60;. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceConfigVariable.new(
  id: SW5zdGFuY2VDb25maWdWYXJpYWJsZToxMjM&#x3D;,
  key: Klaviyo Connection,
  data_type: CONNECTION,
  description: The Klaviyo account to sync with.,
  header: Klaviyo account,
  default_value: daily,
  collection_type: VALUELIST,
  org_only: false,
  pick_list: [hourly, daily],
  meta: {visibleToCustomerDeployer&#x3D;true},
  value: daily,
  status: PENDING,
  authorize_url: https://hub.talon.farm/oauth2/authorize?state&#x3D;abc,
  inputs: null,
  connection: null,
  customer_connection_id: Q3VzdG9tZXJDb25maWdWYXJpYWJsZToxMjM&#x3D;,
  data_source_id: QWN0aW9uOjEyMw&#x3D;&#x3D;,
  data_source_type: picklist
)
```

