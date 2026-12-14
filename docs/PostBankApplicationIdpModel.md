# CybridApiId::PostBankApplicationIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Name for the bank application. |  |
| **bank_guid** | **String** | Bank guid the application is associated to; required for organization tokens, ignored for bank tokens. | [optional] |
| **expires_at** | **Time** | ISO8601 datetime the application expires at; must be in the future. |  |
| **ip_allowlist** | **Array&lt;String&gt;** | List of public IPv4 addresses or CIDR ranges to allowlist for API access. Required for production keys holding a fund-moving scope (trades, transfers, plans or executions). | [optional] |
| **scopes** | **Array&lt;String&gt;** | Scopes the application holds; defaults to every scope of a bank application. Cannot be changed after creation. Access tokens for the application can request only these scopes. | [optional] |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::PostBankApplicationIdpModel.new(
  name: null,
  bank_guid: null,
  expires_at: null,
  ip_allowlist: null,
  scopes: null
)
```

