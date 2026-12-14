# TalonOne::WithinCheckAttributeBlock

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **operator** | **String** | The range comparison operator. Must be &#x60;within&#x60; or &#x60;not(within)&#x60;. | [optional] |
| **start** | [**WithinCheckAttributeBlockStart**](WithinCheckAttributeBlockStart.md) |  |  |
| **_end** | [**WithinCheckAttributeBlockEnd**](WithinCheckAttributeBlockEnd.md) |  |  |
| **start_inclusive** | **Boolean** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;start&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] |
| **end_inclusive** | **Boolean** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;end&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] |
| **timezone_insensitive** | **Boolean** | Only &#x60;false&#x60; is valid for &#x60;within&#x60; and &#x60;not(within)&#x60;. Omitting it has the same effect. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::WithinCheckAttributeBlock.new(
  operator: null,
  start: null,
  _end: null,
  start_inclusive: true,
  end_inclusive: true,
  timezone_insensitive: false
)
```

