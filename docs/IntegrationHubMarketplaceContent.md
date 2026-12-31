# TalonOne::IntegrationHubMarketplaceContent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **content** | **Object** | The content computed by the Integration Hub, for example the options of a picklist or the schema of a JSON form. | [optional] |
| **config_variables** | [**Array&lt;IntegrationHubMarketplaceConfigVariable&gt;**](IntegrationHubMarketplaceConfigVariable.md) | The current values of the instance configuration variables. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceContent.new(
  content: [{&quot;key&quot;:&quot;list-1&quot;,&quot;label&quot;:&quot;Newsletter&quot;}],
  config_variables: null
)
```

