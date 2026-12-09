# TalonOne::OfTypeCheckEventBlock

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **operator** | **String** | The operator applied to the event. Must be &#x60;ofType&#x60;. | [optional] |
| **event_type** | **String** | The event type to check against. |  |
| **matchers** | [**Array&lt;Block&gt;**](Block.md) | Conditions on the event&#39;s attributes. All must pass. A bare &#x60;attribute&#x60; name refers to an event attribute. In requests, each must be a &#x60;checkAttribute&#x60; block without &#x60;onFailure&#x60;. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::OfTypeCheckEventBlock.new(
  operator: ofType,
  event_type: profileCreated,
  matchers: null
)
```

