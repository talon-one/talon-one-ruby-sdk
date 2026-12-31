# TalonOne::ArchiveDigitalPassTemplateResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The unique identifier of the archived digital pass template. |  |
| **status** | **String** | The status of the digital pass template after archiving. |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::ArchiveDigitalPassTemplateResponse.new(
  template_id: 3fa85f64-5717-4562-b3fc-2c963f66afa6,
  status: archived
)
```

