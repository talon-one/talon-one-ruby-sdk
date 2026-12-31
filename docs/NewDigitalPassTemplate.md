# TalonOne::NewDigitalPassTemplate

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | The name of the digital pass template. |  |
| **platform** | **String** | The wallet platform of the digital pass template. |  |
| **body** | **Hash&lt;String, Object&gt;** | The digital pass template configuration containing the following required properties:  - &#x60;version&#x60;: The template format version. Currently only &#x60;1&#x60; is supported. - &#x60;variables&#x60;: The dynamic variables used in the template. - &#x60;assets&#x60;: The named static assets available to the template. - &#x60;payload&#x60;: The platform-specific pass configuration.  |  |

## Example

```ruby
require 'talon_one_sdk'

instance = TalonOne::NewDigitalPassTemplate.new(
  name: Gold membership card,
  platform: apple,
  body: {&quot;version&quot;:1,&quot;variables&quot;:[{&quot;key&quot;:&quot;points&quot;,&quot;source&quot;:&quot;internal&quot;,&quot;path&quot;:&quot;Loyalty.Ledger.CurrentBalance&quot;,&quot;required&quot;:false}],&quot;assets&quot;:{&quot;icon&quot;:{&quot;url&quot;:&quot;https://example.com/icon.png&quot;}},&quot;payload&quot;:{&quot;passJson&quot;:{&quot;description&quot;:&quot;Gold membership card&quot;,&quot;organizationName&quot;:&quot;Example Company&quot;,&quot;storeCard&quot;:{&quot;primaryFields&quot;:[{&quot;key&quot;:&quot;balance&quot;,&quot;label&quot;:&quot;Points&quot;,&quot;value&quot;:&quot;{{ points }}&quot;}]}}}}
)
```

