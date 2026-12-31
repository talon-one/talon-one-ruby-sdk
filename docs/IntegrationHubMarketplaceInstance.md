# TalonOne::IntegrationHubMarketplaceInstance

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | The ID of the instance in the Integration Hub. |  |
| **name** | **String** | The name of the instance. |  |
| **enabled** | **Boolean** | Indicates whether the instance is enabled. |  |
| **config_state** | **String** | The configuration progress of the instance. |  |
| **created_at** | **Time** | Time when the instance was created. | [optional] |
| **last_deployed_at** | **Time** | Time when the instance was last deployed. Absent if it was never deployed. | [optional] |
| **integration_id** | **String** | The ID of the integration version that the instance runs. |  |
| **integration_version_number** | **Integer** | The version number of the integration that the instance runs. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::IntegrationHubMarketplaceInstance.new(
  id: SW5zdGFuY2U6MTIz,
  name: Klaviyo,
  enabled: true,
  config_state: FULLY_CONFIGURED,
  created_at: 2026-12-01T10:00:00Z,
  last_deployed_at: 2026-12-01T10:05:00Z,
  integration_id: SW50ZWdyYXRpb246MTIz,
  integration_version_number: 3
)
```

