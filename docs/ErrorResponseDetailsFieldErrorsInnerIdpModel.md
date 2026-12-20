# CybridApiId::ErrorResponseDetailsFieldErrorsInnerIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **code** | **String** | What is wrong, e.g. missing or invalid_format. |  |
| **fields** | **Array&lt;String&gt;** | The request fields the problem concerns. |  |
| **message** | **String** | The problem, in words. |  |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::ErrorResponseDetailsFieldErrorsInnerIdpModel.new(
  code: null,
  fields: null,
  message: null
)
```

