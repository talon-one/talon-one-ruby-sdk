# TalonOne::UnaryCheckAttributeBlock

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique identifier for this block. | [optional][readonly] |
| **type** | **String** | A block discriminator of type &#x60;checkAttribute&#x60;. |  |
| **tags** | **Array&lt;String&gt;** | Semantic labels attached to this block. | [optional][readonly] |
| **operator** | **String** | The unary operator applied to the attribute. These operators require no comparison value. |  |
| **attribute** | **Object** | The attribute path identifier (e.g. \&quot;$Session.Total\&quot;), or a &#x60;MaskedTime&#x60; object for a day-of-week check. |  |
| **value** | **Object** | The comparison value for scalar operators. To compare only some parts of a time, use a &#x60;MaskedTime&#x60; object with &#x60;equals&#x60; or &#x60;not(equals)&#x60;, or a list of them with &#x60;oneOf&#x60; or &#x60;not(oneOf)&#x60;. With &#x60;equals&#x60; or &#x60;not(equals)&#x60;, an RFC3339 timestamp matches on the date only. | [optional] |
| **min** | **Object** | The minimum value allowed for the &#x60;between&#x60; operator. | [optional] |
| **max** | **Object** | The maximum value allowed for the &#x60;between&#x60; operator. | [optional] |
| **start** | [**CheckAttributeBlockBase1Start**](CheckAttributeBlockBase1Start.md) |  | [optional] |
| **_end** | [**CheckAttributeBlockBase1End**](CheckAttributeBlockBase1End.md) |  | [optional] |
| **start_inclusive** | **Boolean** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;start&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] |
| **end_inclusive** | **Boolean** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;end&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] |
| **timezone_insensitive** | **Boolean** | Whether to compare times without converting them to the time zone of the Application. Applies to &#x60;equals&#x60; and &#x60;not(equals)&#x60; with a &#x60;MaskedTime&#x60; object (default &#x60;false&#x60;) or an RFC3339 timestamp (default &#x60;true&#x60;). &#x60;oneOf&#x60; and &#x60;not(oneOf)&#x60; with a list of &#x60;MaskedTime&#x60; objects ignore this property and do not convert time zones. Must be &#x60;false&#x60; or omitted for &#x60;within&#x60; and &#x60;not(within)&#x60;. | [optional] |
| **values** | **Object** | The set of values to match against for list operators. For location operators (&#x60;in&#x60;, &#x60;not(in)&#x60;), an array of objects with a &#x60;geometry&#x60; (see &#x60;GeoJSONGeometry&#x60;) and an optional &#x60;name&#x60;, or a string reference to a list attribute. For &#x60;oneOf&#x60; and &#x60;not(oneOf)&#x60;, a list of &#x60;MaskedTime&#x60; objects with the same components. | [optional] |
| **count** | **Object** | The count threshold for &#x60;containsAtLeast&#x60; and &#x60;containsExactly&#x60; operators. | [optional] |
| **on_failure** | [**Array&lt;Block&gt;**](Block.md) | Promotion blocks evaluated when this block fails or returns false. | [optional] |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::UnaryCheckAttributeBlock.new(
  id: a1b2c3d4-e5f6-7890-abcd-ef1234567890,
  type: checkAttribute,
  tags: null,
  operator: null,
  attribute: $Session.Total,
  value: 100,
  min: 10,
  max: 100,
  start: null,
  _end: null,
  start_inclusive: true,
  end_inclusive: true,
  timezone_insensitive: false,
  values: [{name&#x3D;Berlin district, geometry&#x3D;{type&#x3D;Point, coordinates&#x3D;[13.405, 52.52]}}],
  count: 2,
  on_failure: null
)
```

