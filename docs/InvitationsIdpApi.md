# CybridApiId::InvitationsIdpApi

All URIs are relative to *https://id.sandbox.cybrid.app*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_invitation**](InvitationsIdpApi.md#create_invitation) | **POST** /api/invitations | Create invitation |
| [**delete_invitation**](InvitationsIdpApi.md#delete_invitation) | **DELETE** /api/invitations/{invitation_guid} | Revoke invitation |
| [**list_invitations**](InvitationsIdpApi.md#list_invitations) | **GET** /api/invitations | List invitations |


## create_invitation

> <InvitationIdpModel> create_invitation(post_invitation_idp_model)

Create invitation

Invites an email address to the caller's organization or to one of its customers. Only organization callers may invite to the organization. Creates no user and no authorization: access is created when the invited user opens the link, signs in with the invited email and continues. The response is the same whether or not the email already has an account or access. The link is returned only here.  An individual customer is invited to the remittance portal and a business customer to the payments portal.  The access an invitation grants is fixed and not chosen by the caller. An organization invitation is read-only, and administrators raise the redeemed user's roles afterwards. A customer invitation carries the minimal scopes of its portal. Inviting the caller's own email is refused.  Required scope: **invitations:execute**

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

api_instance = CybridApiId::InvitationsIdpApi.new
post_invitation_idp_model = CybridApiId::PostInvitationIdpModel.new({type: 'organization', email: 'email_example'}) # PostInvitationIdpModel | 

begin
  # Create invitation
  result = api_instance.create_invitation(post_invitation_idp_model)
  p result
rescue CybridApiId::ApiError => e
  puts "Error when calling InvitationsIdpApi->create_invitation: #{e}"
end
```

#### Using the create_invitation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvitationIdpModel>, Integer, Hash)> create_invitation_with_http_info(post_invitation_idp_model)

```ruby
begin
  # Create invitation
  data, status_code, headers = api_instance.create_invitation_with_http_info(post_invitation_idp_model)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvitationIdpModel>
rescue CybridApiId::ApiError => e
  puts "Error when calling InvitationsIdpApi->create_invitation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **post_invitation_idp_model** | [**PostInvitationIdpModel**](PostInvitationIdpModel.md) |  |  |

### Return type

[**InvitationIdpModel**](InvitationIdpModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_invitation

> delete_invitation(invitation_guid)

Revoke invitation

Kills the link of an invitation that has not been redeemed. The invitation is kept, as revoked, so repeating the request is safe. Access an invitation already granted is removed through the authorization instead.  Required scope: **invitations:execute**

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

api_instance = CybridApiId::InvitationsIdpApi.new
invitation_guid = 'invitation_guid_example' # String | Identifier for the invitation.

begin
  # Revoke invitation
  api_instance.delete_invitation(invitation_guid)
rescue CybridApiId::ApiError => e
  puts "Error when calling InvitationsIdpApi->delete_invitation: #{e}"
end
```

#### Using the delete_invitation_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_invitation_with_http_info(invitation_guid)

```ruby
begin
  # Revoke invitation
  data, status_code, headers = api_instance.delete_invitation_with_http_info(invitation_guid)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue CybridApiId::ApiError => e
  puts "Error when calling InvitationsIdpApi->delete_invitation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **invitation_guid** | **String** | Identifier for the invitation. |  |

### Return type

nil (empty response body)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_invitations

> <InvitationListIdpModel> list_invitations(opts)

List invitations

Retrieves the invitations of the caller: a bank key sees its bank's and an organization its own. The invitation link is never returned.  Required scope: **invitations:read**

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

api_instance = CybridApiId::InvitationsIdpApi.new
opts = {
  page: 56, # Integer | The page index to retrieve.
  per_page: 56, # Integer | The number of entities per page to return.
  type: 'organization', # String | What the invitations grant access to.
  customer_guid: 'customer_guid_example', # String | Comma separated customer guids to list invitations for.
  state: 'pending' # String | State of the invitations.
}

begin
  # List invitations
  result = api_instance.list_invitations(opts)
  p result
rescue CybridApiId::ApiError => e
  puts "Error when calling InvitationsIdpApi->list_invitations: #{e}"
end
```

#### Using the list_invitations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvitationListIdpModel>, Integer, Hash)> list_invitations_with_http_info(opts)

```ruby
begin
  # List invitations
  data, status_code, headers = api_instance.list_invitations_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvitationListIdpModel>
rescue CybridApiId::ApiError => e
  puts "Error when calling InvitationsIdpApi->list_invitations_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | The page index to retrieve. | [optional] |
| **per_page** | **Integer** | The number of entities per page to return. | [optional] |
| **type** | **String** | What the invitations grant access to. | [optional] |
| **customer_guid** | **String** | Comma separated customer guids to list invitations for. | [optional] |
| **state** | **String** | State of the invitations. | [optional] |

### Return type

[**InvitationListIdpModel**](InvitationListIdpModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

