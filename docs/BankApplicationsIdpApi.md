# CybridApiId::BankApplicationsIdpApi

All URIs are relative to *https://id.sandbox.cybrid.app*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_bank_application**](BankApplicationsIdpApi.md#create_bank_application) | **POST** /api/bank_applications | Create bank application |
| [**delete_bank_application**](BankApplicationsIdpApi.md#delete_bank_application) | **DELETE** /api/bank_applications/{client_id} | Delete bank application |
| [**get_bank_application**](BankApplicationsIdpApi.md#get_bank_application) | **GET** /api/bank_applications/{client_id} | Get bank application |
| [**list_bank_applications**](BankApplicationsIdpApi.md#list_bank_applications) | **GET** /api/bank_applications | List bank applications |
| [**update_bank_application**](BankApplicationsIdpApi.md#update_bank_application) | **PATCH** /api/bank_applications/{client_id} | Update bank application |


## create_bank_application

> <ApplicationWithSecretIdpModel> create_bank_application(post_bank_application_idp_model)

Create bank application

Creates a bank OAuth2 application.  Required scope: **bank_applications:execute**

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

api_instance = CybridApiId::BankApplicationsIdpApi.new
post_bank_application_idp_model = CybridApiId::PostBankApplicationIdpModel.new({name: 'name_example', expires_at: Time.now, ip_allowlist: ['ip_allowlist_example']}) # PostBankApplicationIdpModel | 

begin
  # Create bank application
  result = api_instance.create_bank_application(post_bank_application_idp_model)
  p result
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->create_bank_application: #{e}"
end
```

#### Using the create_bank_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApplicationWithSecretIdpModel>, Integer, Hash)> create_bank_application_with_http_info(post_bank_application_idp_model)

```ruby
begin
  # Create bank application
  data, status_code, headers = api_instance.create_bank_application_with_http_info(post_bank_application_idp_model)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApplicationWithSecretIdpModel>
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->create_bank_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **post_bank_application_idp_model** | [**PostBankApplicationIdpModel**](PostBankApplicationIdpModel.md) |  |  |

### Return type

[**ApplicationWithSecretIdpModel**](ApplicationWithSecretIdpModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_bank_application

> delete_bank_application(client_id)

Delete bank application

Deletes an application.  Required scope: **bank_applications:execute**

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

api_instance = CybridApiId::BankApplicationsIdpApi.new
client_id = 'client_id_example' # String | The application client_id or guid.

begin
  # Delete bank application
  api_instance.delete_bank_application(client_id)
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->delete_bank_application: #{e}"
end
```

#### Using the delete_bank_application_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_bank_application_with_http_info(client_id)

```ruby
begin
  # Delete bank application
  data, status_code, headers = api_instance.delete_bank_application_with_http_info(client_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->delete_bank_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **client_id** | **String** | The application client_id or guid. |  |

### Return type

nil (empty response body)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_bank_application

> <ApplicationIdpModel> get_bank_application(client_id)

Get bank application

Retrieves a bank application.  Required scope: **bank_applications:read**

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

api_instance = CybridApiId::BankApplicationsIdpApi.new
client_id = 'client_id_example' # String | The application client_id or guid.

begin
  # Get bank application
  result = api_instance.get_bank_application(client_id)
  p result
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->get_bank_application: #{e}"
end
```

#### Using the get_bank_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApplicationIdpModel>, Integer, Hash)> get_bank_application_with_http_info(client_id)

```ruby
begin
  # Get bank application
  data, status_code, headers = api_instance.get_bank_application_with_http_info(client_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApplicationIdpModel>
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->get_bank_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **client_id** | **String** | The application client_id or guid. |  |

### Return type

[**ApplicationIdpModel**](ApplicationIdpModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_bank_applications

> <ApplicationListIdpModel> list_bank_applications(opts)

List bank applications

Retrieve a list of bank OAuth2 applications.  Required scope: **banks:read**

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

api_instance = CybridApiId::BankApplicationsIdpApi.new
opts = {
  page: 56, # Integer | The page index to retrieve.
  per_page: 56, # Integer | The number of entities per page to return.
  bank_guid: 'bank_guid_example' # String | Bank guid to list applications for; organization tokens only, omitted lists all of its banks.
}

begin
  # List bank applications
  result = api_instance.list_bank_applications(opts)
  p result
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->list_bank_applications: #{e}"
end
```

#### Using the list_bank_applications_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApplicationListIdpModel>, Integer, Hash)> list_bank_applications_with_http_info(opts)

```ruby
begin
  # List bank applications
  data, status_code, headers = api_instance.list_bank_applications_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApplicationListIdpModel>
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->list_bank_applications_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | The page index to retrieve. | [optional] |
| **per_page** | **Integer** | The number of entities per page to return. | [optional] |
| **bank_guid** | **String** | Bank guid to list applications for; organization tokens only, omitted lists all of its banks. | [optional] |

### Return type

[**ApplicationListIdpModel**](ApplicationListIdpModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_bank_application

> <ApplicationIdpModel> update_bank_application(client_id, patch_application_idp_model)

Update bank application

Updates a bank application.  Required scope: **bank_applications:write**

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

api_instance = CybridApiId::BankApplicationsIdpApi.new
client_id = 'client_id_example' # String | The application client_id or guid.
patch_application_idp_model = CybridApiId::PatchApplicationIdpModel.new # PatchApplicationIdpModel | 

begin
  # Update bank application
  result = api_instance.update_bank_application(client_id, patch_application_idp_model)
  p result
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->update_bank_application: #{e}"
end
```

#### Using the update_bank_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApplicationIdpModel>, Integer, Hash)> update_bank_application_with_http_info(client_id, patch_application_idp_model)

```ruby
begin
  # Update bank application
  data, status_code, headers = api_instance.update_bank_application_with_http_info(client_id, patch_application_idp_model)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApplicationIdpModel>
rescue CybridApiId::ApiError => e
  puts "Error when calling BankApplicationsIdpApi->update_bank_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **client_id** | **String** | The application client_id or guid. |  |
| **patch_application_idp_model** | [**PatchApplicationIdpModel**](PatchApplicationIdpModel.md) |  |  |

### Return type

[**ApplicationIdpModel**](ApplicationIdpModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

