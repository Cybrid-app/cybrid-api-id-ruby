# CybridApiId::AuthorizationsIdpApi

All URIs are relative to *https://id.sandbox.cybrid.app*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**list_authorizations**](AuthorizationsIdpApi.md#list_authorizations) | **GET** /api/authorizations | List Authorizations |
| [**remove_authorization**](AuthorizationsIdpApi.md#remove_authorization) | **DELETE** /api/authorizations/{guid} | Remove Authorization |


## list_authorizations

> <UserAuthorizationListIdpModel> list_authorizations(opts)

List Authorizations

Retrieve a list of the authorizations users hold on resources you own.  Required scope: **authorizations:read**

### Examples

```ruby
require 'time'
require 'cybrid_api_id_ruby'
# setup authorization
CybridApiId.configure do |config|
  # Configure OAuth2 access token for authorization: oauth2
  config.access_token = 'YOUR ACCESS TOKEN'

  # Configure Bearer authorization (JWT): BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = CybridApiId::AuthorizationsIdpApi.new
opts = {
  page: 56, # Integer | The page index to retrieve.
  per_page: 56, # Integer | The number of entities per page to return.
  type: 'organization', # String | What the authorizations grant access to.
  customer_guid: 'customer_guid_example', # String | Comma separated customer guids to list authorizations for.
  bank_guid: 'bank_guid_example', # String | Comma separated bank guids to list customer authorizations for.
  user_guid: 'user_guid_example' # String | Comma separated user guids to list authorizations for.
}

begin
  # List Authorizations
  result = api_instance.list_authorizations(opts)
  p result
rescue CybridApiId::ApiError => e
  puts "Error when calling AuthorizationsIdpApi->list_authorizations: #{e}"
end
```

#### Using the list_authorizations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UserAuthorizationListIdpModel>, Integer, Hash)> list_authorizations_with_http_info(opts)

```ruby
begin
  # List Authorizations
  data, status_code, headers = api_instance.list_authorizations_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UserAuthorizationListIdpModel>
rescue CybridApiId::ApiError => e
  puts "Error when calling AuthorizationsIdpApi->list_authorizations_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | The page index to retrieve. | [optional] |
| **per_page** | **Integer** | The number of entities per page to return. | [optional] |
| **type** | **String** | What the authorizations grant access to. | [optional] |
| **customer_guid** | **String** | Comma separated customer guids to list authorizations for. | [optional] |
| **bank_guid** | **String** | Comma separated bank guids to list customer authorizations for. | [optional] |
| **user_guid** | **String** | Comma separated user guids to list authorizations for. | [optional] |

### Return type

[**UserAuthorizationListIdpModel**](UserAuthorizationListIdpModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## remove_authorization

> remove_authorization(guid)

Remove Authorization

Removes a user's access to a resource you own and ends the sessions that access backs. Removing an authorization already removed succeeds.  Required scope: **authorizations:execute**

### Examples

```ruby
require 'time'
require 'cybrid_api_id_ruby'
# setup authorization
CybridApiId.configure do |config|
  # Configure OAuth2 access token for authorization: oauth2
  config.access_token = 'YOUR ACCESS TOKEN'

  # Configure Bearer authorization (JWT): BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = CybridApiId::AuthorizationsIdpApi.new
guid = 'guid_example' # String | Identifier for the authorization.

begin
  # Remove Authorization
  api_instance.remove_authorization(guid)
rescue CybridApiId::ApiError => e
  puts "Error when calling AuthorizationsIdpApi->remove_authorization: #{e}"
end
```

#### Using the remove_authorization_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> remove_authorization_with_http_info(guid)

```ruby
begin
  # Remove Authorization
  data, status_code, headers = api_instance.remove_authorization_with_http_info(guid)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue CybridApiId::ApiError => e
  puts "Error when calling AuthorizationsIdpApi->remove_authorization_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **guid** | **String** | Identifier for the authorization. |  |

### Return type

nil (empty response body)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

