# TalonOne::CampaignStoreBudgetLimitConfig

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **action** | **String** | The limitable action to which this [budget limit](https://docs.talon.one/docs/product/campaigns/settings/manage-campaign-budgets) applies. For example: - &#x60;setDiscount&#x60; - &#x60;setDiscountEffect&#x60; - &#x60;createCoupon&#x60; - &#x60;redeemCoupon&#x60; - &#x60;createReferral&#x60; - &#x60;redeemReferral&#x60; - &#x60;createLoyaltyPoints&#x60; - &#x60;createLoyaltyPointsEffect&#x60; - &#x60;redeemLoyaltyPoints&#x60; - &#x60;redeemLoyaltyPointsEffect&#x60; - &#x60;awardGiveaway&#x60; - &#x60;customEffect&#x60; - &#x60;callApi&#x60; - &#x60;addFreeItemEffect&#x60;  |  |
| **limit** | **Float** | The value to set for the limit. |  |
| **period** | **String** | The period on which the budget limit recurs. | [optional] |
| **entities** | **Array&lt;String&gt;** | The entity that this limit applies to. |  |
| **imported** | **Boolean** | Indicates whether this limit configuration is managed via a CSV file. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::CampaignStoreBudgetLimitConfig.new(
  action: createCoupon,
  limit: 1000,
  period: yearly,
  entities: [Coupon],
  imported: null
)
```

