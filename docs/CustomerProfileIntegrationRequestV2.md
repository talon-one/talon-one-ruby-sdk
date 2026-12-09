# TalonOne::CustomerProfileIntegrationRequestV2

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **attributes** | **Hash&lt;String, Object&gt;** | Arbitrary properties associated with this item. | [optional] |
| **evaluable_campaign_ids** | **Array&lt;Integer&gt;** | When using the &#x60;dry&#x60; query parameter, use this property to list the campaign to be evaluated by the Rule Engine.  These campaigns will be evaluated, even if they are disabled, allowing you to test specific campaigns before activating them.  | [optional] |
| **response_content** | **Array&lt;String&gt;** | Extends the response with the chosen data entities. Use this property to get as much data back as needed from one request instead of sending extra requests to other endpoints.  | [optional] |
| **audiences_changes** | [**ProfileAudiencesChanges**](ProfileAudiencesChanges.md) | Audiences memberships changes for this profile. | [optional] |
| **loyalty_cards** | **Array&lt;String&gt;** | The identifier of the loyalty card linked to this customer profile. You  can provide only one loyalty card.  **Note**: This property is allowed only when the &#x60;runRuleEngine&#x60; query  parameter is &#x60;true&#x60;. Otherwise, the request fails with a &#x60;400&#x60; error.  | [optional] |
| **reward_integration_ids** | **Array&lt;String&gt;** | The integration IDs of the unlocked rewards that can be used in this request.  | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::CustomerProfileIntegrationRequestV2.new(
  attributes: {Language&#x3D;english, ShippingCountry&#x3D;DE},
  evaluable_campaign_ids: [10, 12],
  response_content: [triggeredCampaigns, customerProfile],
  audiences_changes: null,
  loyalty_cards: [loyalty-card-1],
  reward_integration_ids: [5c0b5e6d-3f8a-4c2b-9f1e-2a7d6b4c8e90]
)
```

