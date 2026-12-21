# CybridApiId::UserAuthorizationIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **guid** | **String** | Auto-generated unique identifier for the authorization. |  |
| **user_guid** | **String** | Identifier of the user holding the authorization. |  |
| **email** | **String** | The user&#39;s email address. |  |
| **type** | **String** | What the authorization grants access to: an organization or a customer. |  |
| **organization_guid** | **String** | Identifier of the organization that owns the resource. |  |
| **bank_guid** | **String** | Identifier of the bank the customer belongs to. Only present for customer authorizations. |  |
| **customer_guid** | **String** | Identifier of the customer. Only present for customer authorizations. |  |
| **portal** | **String** | The portal the authorization routes the user to. Only present for customer authorizations. |  |
| **created_at** | **Time** | ISO8601 datetime the record was created at. |  |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::UserAuthorizationIdpModel.new(
  guid: null,
  user_guid: null,
  email: null,
  type: null,
  organization_guid: null,
  bank_guid: null,
  customer_guid: null,
  portal: null,
  created_at: null
)
```

