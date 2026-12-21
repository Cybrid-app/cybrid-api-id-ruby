# CybridApiId::InvitationListIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total** | **Integer** | The total number of records available. |  |
| **page** | **Integer** | The page index to retrieve. |  |
| **per_page** | **Integer** | The number of entities per page to return. |  |
| **objects** | [**Array&lt;InvitationIdpModel&gt;**](InvitationIdpModel.md) |  |  |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::InvitationListIdpModel.new(
  total: null,
  page: null,
  per_page: null,
  objects: null
)
```

