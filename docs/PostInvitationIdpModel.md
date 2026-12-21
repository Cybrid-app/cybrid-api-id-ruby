# CybridApiId::PostInvitationIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | What the invitation grants access to: the caller&#39;s organization, or one of its customers. Only organization callers may invite to the organization. |  |
| **customer_guid** | **String** | Guid of the customer to invite to. Required when type is customer. | [optional] |
| **email** | **String** | The email address the invitation is for. |  |
| **expires_in** | **Integer** | Seconds until the invitation expires. Defaults to the maximum. | [optional] |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::PostInvitationIdpModel.new(
  type: null,
  customer_guid: null,
  email: null,
  expires_in: null
)
```

