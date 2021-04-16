# API V2 Documentation

## Overview

The V2 API uses the [Doorkeeper gem](https://github.com/doorkeeper-gem/doorkeeper). Doorkeeper works with the existing Devise gem and provides us with a community managed solution for managing our API authentication and authorization. It follows conventional OAuth2 standards which means that it will be easier for external applications to integrate with a DMPRoadmap system because we are now using standard Oauth practices and external systems can use the standard OAuth2 libraries and packages for their respective systems. For example: the [Oauth2 gem for ruby](https://github.com/oauth-xx/oauth2) and [python-oauth2](https://pypi.org/project/python-oauth2/), etc.

Note that while much of the functionality to fetch Templates and Plans is the same between V1 and V2, the methods in which an API Client authenticates and retrieves an access token has changed.

**The V2 API does not support individual User authentication.** It is meant explicitly for interactions with other systems. A regular user or Org Admin can still use V0 and V1 of the API. If an individual user truly needs access to V2 then a Super Admin can create an ApiClient entry for them through the UI. If a user does need access it may be a good idea to understand why and determine if it would be more appropriate to solve their need via an added feature or functionality to the UI.

## Authentication

V2 uses Oauth2 for authentication and supports the `client_credentials` and `authorization_code` OAuth grant types. A client must authenticate and retrieve an access token to use when calling the other endpoints of the API.

A detailed discussion of OAuth2 is beyond the scope of this wiki article. Instead we will only focus on DMPRoadmap's specific implementation.

An client can access data via three methods:
1. Clients can access 'public' data by default (and any DMPs they have created via the API) with the `client_credentials`. 
2. Clients can request access to a User's data with an OAuth `authorization_code`. 
3. Clients who are considered 'trusted' can access all data with their `client_credentials`.

Note that 'public' data currently refers to the listing of templates (id, title and description) and any plans that are 'publicly_visible'

### Client Credentials

The `client_credentials` grant type can be used by a client to access data directly (see above for what data they can access) without the need for User authorization.

To retrieve an access token the client must send their `client_id` and `client_secret`. For example:
```shell
curl -v http://localhost:3000/oauth/token \
  -X POST \
  -d "grant_type=client_credentials&client_id=12345&client_secret=ABCDEFG"
```

Note that access tokens acquired via this method are short-lived (expire in 2 hours by default).

### Authorization Code

The `authorization_code` grant type allows a client to request authorization from a User to access data on their behalf. The client, via some mechanism in their system (e.g. a button in the UI), sends this API a request for an authorization code. 

Notes: 
- For this process to work the ApiClient must have a callback URL defined within their own system. An authorization code gets sent to this callback URL after the User has signed in and authorized the request.
- Specific 'scopes' must be provided along with the request. The ApiClient must have permission to use these scopes and the client should specify ALL scopes they intend to use. The user will be presented with the list of scopes to help them identify exactly what the ApiClient will be given access to

Example request for user authorization: 
`http://localhost:3000/oauth/authorize?client_id=12345&redirect_uri=http%3A%2F%2Flocalhost%3A3001%2Foauth2%2Fcallback&response_type=code&scope=read_dmps`

Assuming the request was valid, the following sequence of events occurs:

First, the user will be sent to a Doorkeeper specific version of the sign in page (if they are already signed in on a different browser tab/window then this screen is skipped).

Second, the user will be presented with a page outlining the specific scopes the ApiClient would like to access and two buttons, one that allows them to authorize the request and the other that lets them deny the request.

Third, once the user has made their decision a call is made to the specified `redirect_uri` with the authorization code. For example `https://localhost:3001/oauth2/callback?code=MY_AUTHORIZATION_CODE`

Fourth, the ApiClient can then use that code to request an access token for the user. For example:
```shell
curl -v http://localhost:3000/oauth/token \
  -X POST \
  -d "grant_type=authorization_code&client_id=12345&client_secret=ABCDEFG&code=MY_AUTHORIZATION_CODE&redirect_uri=http%3A%2F%2Flocalhost%3A3001%2Foauth2%2Fcallback"
```

If the user is not logged into your DMPRoadmap system then they are presented with a simplified version of the sign in screen and asked to login.

Once the user has been authenticated within the DMPRoadmap system they are presented with a screen asking them to authorize the client to access their data.

The user's authorization generates a unique authorization code that the ApiClient can then use in subsequent requests for an access token. The access token that is created does not expire. The ApiClient can store this token for future requests which will negate the need for the User to sign in to your DMPRoadmap system every time their interactions within the ApiClient's system would trigger a request to this API.

Note access tokens for Users are long-lived (1 month by default) this prevents the need for the User to re-authorize the interaction every few minutes/hours. A User can revoke these access tokens from the API Token tab on their profile page at any time! 

### Responses

If the token request was successful an `HTTP 200 OK` will be issued along with the following JSON response:
```json
{
  "access_token": "cdmn2PW9W8w_yiaIprohLN7iDTTfVPNKNnLK1LT4how",
  "token_type": "Bearer",
  "scope": "public",
  "created_at": 1618500601
}
```

Note that 'public' is the default scope. In the case of an `authorization_code` token, the specific scopes identified when requesting authorization will be returned (e.g. 'read_dmps').

If there was an issue with the authorization code whether it is unknown, expired or has been revoked, an `HTTP 400 BAD REQUEST` will be issued along with the following JSON response:
```json
{ 
  "error": "invalid_grant", 
  "error_description": "The provided authorization grant is invalid, expired, revoked, does not match the redirection URI used in the authorization request, or was issued to another client." 
}
```

## Accessing the API

All requests made to the API require the use of an access token. The tokens are acquired via one of the 2 scenarios outlined above. The access token should be sent within an 'Authorization' header.

### Fetching a list of available templates

An ApiClient can fetch the list of available templates. If they are associated with a particular Organization then they will receive a list of all publicly visible templates along with any organizational templates. If not then they will only see the publicly visible templates.

The information contains a list of titles, descriptions, the template id and the Org/Affiliation that owns the template. 

The `template_id` can be used on subsequent requests to create a Plan or to provide additional context (e.g. description) to the `dmproadmap_template` that accompanies the JSON representation of a Plan.

This endpoint should be used via a `client_credentials` access token.

```shell
curl -v http://localhost:3000/api/v1/templates \
  -H "Accept: application/json" \
  -H "Authorization: Bearer cdmn2PW9W8w_yiaIprohLN7iDTTfVPNKNnLK1LT4how"
```

Example response (truncated to display one record):
```json
{
 "application": "dmptool-dev",
 "api_version": 2,
 "source": "GET /api/v2/templates",
 "time": "2021-04-16T11:44:09-07:00",
 "caller": "my_api_client",
 "code": 200,
 "message": "OK",
 "page": 1,
 "per_page": 20,
 "total_items": 38,
 "next": "/api/v2/templates?page=2&per_page=20",
 "items": [
   {  
     "dmp_template" {
       "title": "Alfred P. Sloan Foundation",
       "description": "",
       "version": 3,
       "created": "2018-02-13T07:18:08Z",
       "modified": "2020-07-07T20:22:21Z",
       "affiliation": {
         "name": "Alfred P. Sloan Foundation",
         "abbreviation": "Sloan",
         "affiliation_id": { "type": "ror", "identifier": "https://ror.org/052csg198" }
       },
       "template_id": { "type": "other", "identifier": "437" }
      }
    }
  ]
}
```

### Fetching a list of available plans


### Fetching a single plan

### Downloading the plan PDF 


## API Responses Errors

If the access token used to make the request is no longer valid an `HTTP 401 UNAUTHORIZED` message will be returned along with the following JSON response. In this situation the ApiClient should attempt to acquire a new access token (see above).
```
{
  "api_version": 2,
  "source": "GET /api/v2/plans",
  "time": "2021-04-16T11:31:28-07:00",
  "code": 401,
  "message": "Unauthorized",
  "total_items": 0,
  "items": [

  ],
  "errors": [
    "token is invalid, expired or has been revoked"
  ]
}
```

In situations where the requested item does not exist or the access token does not have permission to access the item, an `HTTP 404 NOT FOUND` is returned along with the following JSON:
```json
{ 
  "application": "DMPRoadmap",
  "source": "GET /api/v1/plans/123",
  "time": "2020-02-07T14:04:01-07:00",
  "caller": "my_api_client",
  "code": 404,
  "message": "NOT FOUND", 
  "total_items": 0, 
  "items": [],
  "errors": ["plan could not be found"],
}
```

In the event that a fatal error is thrown from any of the API endpoints an `HTTP 500 INTERNAL SERVER ERROR` will be returned along with the following JSON body:
```json
{  
  "application": "DMPRoadmap",
  "source": "POST /api/v1/plans/",
  "time": "2020-02-07T14:04:01-07:00",
  "caller": "my_api_client",
  "code": 500,
  "message": "INTERNAL SERVER ERROR", 
  "total_items": 0, 
  "items": [],
  "errors": [], 
}
```

The DMPRoadmap system's administrator will need to check your logs to determine the root cause of these fatal errors.

## Scopes

Scopes are not applicable to API v0 or v1. By default all API Clients have access to the 'Public' scope. The public scope allows the client to access the template list and any publicly visible plans (and organisationally visible plans if they are associated with an organisation). The scopes listed above will allow the client to authorize individual users and perform the specified action on their behalf. For example if the external system wants to attach dataset DOIs to a user's plan then you would need to enable the 'Read DMPs' and 'Edit DMPs' scopes.

## Further Reading

- [Doorkeeper gem documentation](https://github.com/doorkeeper-gem/doorkeeper)
- [Excellent overview of the different OAuth grant types](https://alexbilbie.com/guide-to-oauth-2-grants/)
- [Nice overview of how OAuth works](https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc)