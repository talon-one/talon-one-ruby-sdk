# TalonOne::ConnectedToSessionCheckEventBlock

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique identifier for this block. | [optional][readonly] |
| **type** | **String** | A block discriminator of type &#x60;checkEvent&#x60;. |  |
| **tags** | **Array&lt;String&gt;** | Semantic labels attached to this block. | [optional][readonly] |
| **operator** | **String** | The operator applied to the event. Must be &#x60;connectedToSession&#x60;. |  |
| **event_type** | **String** | The event type to check against. Required for &#x60;ofType&#x60; and not allowed for &#x60;connectedToSession&#x60;. | [optional] |
| **matchers** | [**Array&lt;Block&gt;**](Block.md) | Conditions on the event&#39;s attributes. All must pass. A bare &#x60;attribute&#x60; name refers to an event attribute. Not allowed for &#x60;connectedToSession&#x60;. In requests, each must be a &#x60;checkAttribute&#x60; block without &#x60;onFailure&#x60;. | [optional] |
| **on_failure** | [**Array&lt;Block&gt;**](Block.md) | Promotion blocks evaluated when this block fails or returns false. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ConnectedToSessionCheckEventBlock.new(
  id: a1b2c3d4-e5f6-7890-abcd-ef1234567890,
  type: checkEvent,
  tags: null,
  operator: connectedToSession,
  event_type: profileCreated,
  matchers: null,
  on_failure: null
)
```

