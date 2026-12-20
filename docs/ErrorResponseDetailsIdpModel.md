# CybridApiId::ErrorResponseDetailsIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **allowed_values** | **Array&lt;String&gt;** | The values accepted, any one of which is enough. Optional when message_code is invalid_subject. | [optional] |
| **required_values** | **Array&lt;String&gt;** | The values needed, all of which are required. Optional when message_code is invalid_scopes. | [optional] |
| **field_errors** | [**Array&lt;ErrorResponseDetailsFieldErrorsInnerIdpModel&gt;**](ErrorResponseDetailsFieldErrorsInnerIdpModel.md) | The problems with request fields, one per problem. Optional when message_code is invalid_parameter. | [optional] |
| **resource_guid** | **String** | The guid of the existing resource. Optional when message_code is idempotency_key_not_replayable. | [optional] |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::ErrorResponseDetailsIdpModel.new(
  allowed_values: null,
  required_values: null,
  field_errors: null,
  resource_guid: null
)
```

