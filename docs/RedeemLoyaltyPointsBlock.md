# TalonOne::RedeemLoyaltyPointsBlock

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique identifier for this block. | [optional][readonly] |
| **type** | **String** | Identifies the block variant and determines which additional properties are present in it. |  |
| **tags** | **Array&lt;String&gt;** | Semantic labels attached to this block. | [optional][readonly] |
| **program** | [**LoyaltyProgramBlockReference**](LoyaltyProgramBlockReference.md) | The loyalty program whose balance points are deducted from. |  |
| **subledger** | **String** | The name of the subledger to deduct points from. Can be empty if this block deducts from the loyalty program&#39;s main ledger instead of a subledger. |  |
| **value** | [**RedeemLoyaltyPointsBlock1Value**](RedeemLoyaltyPointsBlock1Value.md) |  |  |
| **name** | **String** | A custom description recorded as the reason for the point deduction. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::RedeemLoyaltyPointsBlock.new(
  id: a1b2c3d4-e5f6-7890-abcd-ef1234567890,
  type: null,
  tags: null,
  program: null,
  subledger: main,
  value: null,
  name: Purchase Deduction
)
```

