# CybridApiId::InvitationIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **guid** | **String** | Auto-generated unique identifier for the invitation. |  |
| **type** | **String** | What the invitation grants access to: an organization or a customer. |  |
| **organization_guid** | **String** | Guid of the organization that owns the invitation. |  |
| **bank_guid** | **String** | Guid of the bank that owns the invitation. Only present for customer invitations. |  |
| **customer_guid** | **String** | Guid of the customer the invitation grants access to. Only present for customer invitations. |  |
| **portal** | **String** | Portal the invitation routes to. Individual customers use remittance and business customers use payments. |  |
| **email** | **String** | The lower-cased email address the invitation is for. |  |
| **state** | **String** | State of the invitation. |  |
| **expires_at** | **Time** | ISO8601 datetime the invitation expires at. |  |
| **created_at** | **Time** | ISO8601 datetime the record was created at. |  |
| **invite_url** | **String** | The link that redeems the invitation. Returned once, on creation, and never again. | [optional] |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::InvitationIdpModel.new(
  guid: null,
  type: null,
  organization_guid: null,
  bank_guid: null,
  customer_guid: null,
  portal: null,
  email: null,
  state: null,
  expires_at: null,
  created_at: null,
  invite_url: null
)
```

