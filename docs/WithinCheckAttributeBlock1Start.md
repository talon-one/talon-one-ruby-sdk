# TalonOne::WithinCheckAttributeBlock1Start

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **time** | **Object** | The time to compare. |  |
| **components** | **Array&lt;String&gt;** | The parts of &#x60;time&#x60; to compare: &#x60;year&#x60;, &#x60;month&#x60;, &#x60;day&#x60;, &#x60;hour&#x60; or &#x60;minute&#x60;. &#x60;equals&#x60; and &#x60;not(equals)&#x60; also accept &#x60;second&#x60; unless &#x60;timezoneInsensitive&#x60; is &#x60;true&#x60;. A day-of-week &#x60;attribute&#x60; uses &#x60;dayOfWeek&#x60;. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::WithinCheckAttributeBlock1Start.new(
  time: 2024-05-01T00:00:00Z,
  components: [year, month, day]
)
```

