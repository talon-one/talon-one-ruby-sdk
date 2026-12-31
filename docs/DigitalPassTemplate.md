# TalonOne::DigitalPassTemplate

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The ID of the digital pass template. |  |
| **loyalty_program_id** | **Integer** | The ID of the loyalty program the digital pass template belongs to. |  |
| **name** | **String** | The name of the digital pass template. |  |
| **platform** | **String** | The wallet platform of the digital pass template. |  |
| **status** | **String** | The status of the digital pass template.  An archived template cannot be used to generate new digital passes.  |  |
| **body** | **Hash&lt;String, Object&gt;** | The digital pass template configuration, including its version, variables, assets, and platform-specific payload.  |  |
| **created_at** | **Time** | The date and time the digital pass template was created. |  |
| **updated_at** | **Time** | The date and time the digital pass template was last updated. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::DigitalPassTemplate.new(
  template_id: 3fa85f64-5717-4562-b3fc-2c963f66afa6,
  loyalty_program_id: 33,
  name: Gold membership card,
  platform: apple,
  status: active,
  body: {&quot;version&quot;:1,&quot;variables&quot;:[],&quot;assets&quot;:{},&quot;payload&quot;:{&quot;description&quot;:&quot;Gold membership card&quot;,&quot;organizationName&quot;:&quot;Example Company&quot;}},
  created_at: 2027-01-15T10:00:00Z,
  updated_at: 2027-01-16T12:00:00Z
)
```

