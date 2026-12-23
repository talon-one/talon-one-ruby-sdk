# TalonOne::UpdateTierBlock

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique identifier for this block. | [optional][readonly] |
| **type** | **String** | Identifies the block variant and determines which additional properties are present in it. |  |
| **tags** | **Array&lt;String&gt;** | Semantic labels attached to this block. | [optional][readonly] |
| **operator** | **String** | The action to perform. |  |
| **program** | [**UpdateTierBlock1Program**](UpdateTierBlock1Program.md) |  | [optional] |
| **subledger** | **String** | The name of the subledger to update the tier in, if subledgers are enabled for the loyalty program. Can be empty if this block boosts the tier in the loyalty program&#39;s main ledger instead of a subledger. |  |
| **tier** | [**TierBlockReference**](TierBlockReference.md) | The tier to update. |  |
| **reason** | **String** | The reason for the tier update.  |  |
| **expiry_date** | **Object** | Expiration date of the loyalty tier boost. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::UpdateTierBlock.new(
  id: a1b2c3d4-e5f6-7890-abcd-ef1234567890,
  type: null,
  tags: null,
  operator: boost,
  program: null,
  subledger: main,
  tier: null,
  reason: Subscription to newsletter,
  expiry_date: 2026-12-31T00:00:00Z
)
```

