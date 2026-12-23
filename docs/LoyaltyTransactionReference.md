# TalonOne::LoyaltyTransactionReference

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **transaction_uuid** | **String** | The identifier of the addition transaction in the loyalty ledger. |  |
| **amount** | **Float** | The number of points deducted from this addition transaction. |  |
| **created** | **Time** | The timestamp when the addition transaction was created. |  |
| **expiry_date** | **Time** | The expiry date of the points in the addition transaction. This property is  returned only when the points have an expiry date.  | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::LoyaltyTransactionReference.new(
  transaction_uuid: 1a6a7599-2622-4489-9034-5a62da3944e0,
  amount: 50,
  created: 2026-01-10T09:00:00Z,
  expiry_date: 2026-12-31T23:59:59Z
)
```

