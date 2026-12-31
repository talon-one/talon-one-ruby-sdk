# TalonOne::NewIntegrationHubMarketplaceInstance

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **integration_id** | **String** | The ID of the marketplace integration to create an instance of. |  |
| **name** | **String** | The name of the new instance. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::NewIntegrationHubMarketplaceInstance.new(
  integration_id: SW50ZWdyYXRpb246MTIz,
  name: Klaviyo EU
)
```

