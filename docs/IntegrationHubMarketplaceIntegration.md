# TalonOne::IntegrationHubMarketplaceIntegration

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | The ID of the latest marketplace version of the integration in the Integration Hub. |  |
| **name** | **String** | The name of the integration. |  |
| **description** | **String** | The description of the integration shown in the marketplace. |  |
| **category** | **String** | The marketplace category of the integration. |  |
| **avatar_url** | **String** | The relative URL of the integration&#39;s avatar in the Integration Hub. | [optional] |
| **allow_multiple_instances** | **Boolean** | Indicates whether the integration can be activated more than once. |  |
| **version_sequence_id** | **String** | The identifier shared by all versions of the integration. |  |
| **instances** | [**Array&lt;IntegrationHubMarketplaceInstance&gt;**](IntegrationHubMarketplaceInstance.md) | The instances of this integration that exist for the current deployment. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceIntegration.new(
  id: SW50ZWdyYXRpb246MTIz,
  name: Klaviyo,
  description: Sync customer profiles and coupons with Klaviyo.,
  category: Marketing,
  avatar_url: /media/integration/avatar.png,
  allow_multiple_instances: false,
  version_sequence_id: 4f1c2b0e-6a5d-4c8e-9b1f-1d2e3f4a5b6c,
  instances: null
)
```

