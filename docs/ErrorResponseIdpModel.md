# CybridApiId::ErrorResponseIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **Integer** | Status code for Http Request |  |
| **error_message** | **String** | Error message |  |
| **message_code** | **String** | Message code for Error |  |
| **details** | [**ErrorResponseDetailsIdpModel**](ErrorResponseDetailsIdpModel.md) |  | [optional] |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::ErrorResponseIdpModel.new(
  status: null,
  error_message: null,
  message_code: null,
  details: null
)
```

