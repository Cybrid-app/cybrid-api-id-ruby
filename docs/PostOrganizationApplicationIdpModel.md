# CybridApiId::PostOrganizationApplicationIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Name for the organization application. |  |
| **expires_at** | **Time** | ISO8601 datetime the application expires at; must be in the future. |  |
| **ip_allowlist** | **Array&lt;String&gt;** | List of public IPv4 addresses or CIDR ranges to allowlist for API access. Required for production keys holding a fund-moving scope (trades, transfers, plans or executions). | [optional] |
| **scopes** | **Array&lt;String&gt;** | Scopes the application holds; defaults to every scope of an organization application. Cannot be changed after creation. Access tokens for the application can request only these scopes. | [optional] |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::PostOrganizationApplicationIdpModel.new(
  name: null,
  expires_at: null,
  ip_allowlist: null,
  scopes: null
)
```

