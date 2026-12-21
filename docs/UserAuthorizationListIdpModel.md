# CybridApiId::UserAuthorizationListIdpModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total** | **Integer** | The total number of records available. |  |
| **page** | **Integer** | The page index to retrieve. |  |
| **per_page** | **Integer** | The number of entities per page to return. |  |
| **objects** | [**Array&lt;UserAuthorizationIdpModel&gt;**](UserAuthorizationIdpModel.md) |  |  |

## Example

```ruby
require 'cybrid_api_id_ruby'

instance = CybridApiId::UserAuthorizationListIdpModel.new(
  total: null,
  page: null,
  per_page: null,
  objects: null
)
```

