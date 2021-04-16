# API V2 Documentation

## Overview

The V2 API uses the [Doorkeeper gem](https://github.com/doorkeeper-gem/doorkeeper). Doorkeeper works with the existing Devise gem and provides us with a community managed solution for managing our API authentication and authorization. It follows conventional OAuth2 standards which means that it will be easier for external applications to integrate with the DMPTool because we are now using standard Oauth practices and external systems can use the standard OAuth2 libraries and packages for their respective systems. For example: the [Oauth2 gem for ruby](https://github.com/oauth-xx/oauth2) and [python-oauth2](https://pypi.org/project/python-oauth2/), etc.

Note that while much of the functionality to fetch Templates and Plans is the same between V1 and V2, the methods in which an API Client authenticates and retrieves an access token has changed.

**The V2 API does not support individual User authentication.** It is meant explicitly for interactions with other systems. A regular user or Org Admin can still use V0 and V1 of the API. If an individual user truly needs access to V2 then a Super Admin can create an ApiClient entry for them through the UI. If a user does need access it may be a good idea to understand why and determine if it would be more appropriate to solve their need via an added feature or functionality to the UI.

# Table of Contents
1. [Authentication](#authentication)
  a. [Client Credentials](#client-credentials)
  b. [Authorization Codes](#authorization-code)
  c. [Responses](#responses)
2. [Accessing the API](#accessing-the-api)
  a. [Fetching a list of available templates](#fetching-a-list-of-available-templates)
  b. [Fetching a list of available plans](#fetching-a-list-of-available-plans)
  c. [Fetching a single plan](#fetching-a-single-plan)
  d. [Downloading the plan PDF](#downloading-the-plan-pdf)
3. [API Responses Errors](#api-response-errors)
4. [Authorization Code Scoping](#authorization-code-scoping)
5. [Pagination](#pagination)
6. [Doorkeeper Configuration](#doorkeeper-configuration)
7. [Further Reading](#further-reading)

## Authentication

V2 uses Oauth2 for authentication and supports the `client_credentials` and `authorization_code` OAuth grant types. A client must authenticate and retrieve an access token to use when calling the other endpoints of the API.

A detailed discussion of OAuth2 is beyond the scope of this wiki article. Instead we will only focus on DMPTool's specific implementation. If you are new to OAuth please see the Further Reading list below for some articles that provide an overview.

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

If the user is not logged into the DMPTool system then they are presented with a simplified version of the sign in screen and asked to login.

Once the user has been authenticated within the DMPTool system they are presented with a screen asking them to authorize the client to access their data.

The user's authorization generates a unique authorization code that the ApiClient can then use in subsequent requests for an access token. The access token that is created does not expire. The ApiClient can store this token for future requests which will negate the need for the User to sign in to the DMPTool every time their interactions within the ApiClient's system would trigger a request to this API.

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
curl -v http://localhost:3000/api/v2/templates \
  -H "Accept: application/json" \
  -H "Authorization: Bearer cdmn2PW9W8w_yiaIprohLN7iDTTfVPNKNnLK1LT4how"
```

Example successful responses return an `HTTP 200 OK` (truncated to display one record):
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
       "title": "Example Template",
       "description": "A brief description of what this template should be used for",
       "version": 3,
       "created": "2018-02-13T07:18:08Z",
       "modified": "2020-07-07T20:22:21Z",
       "affiliation": {
         "name": "Example Funding Organization",
         "abbreviation": "EFO",
         "affiliation_id": { "type": "ror", "identifier": "https://ror.org/abcd123xyz" }
       },
       "template_id": { "type": "other", "identifier": "123" }
     }
   }
 ]
}
```

### Fetching a list of available plans

The API client can use this endpoint to fetch high level information about plans. Each entry contains the plan's title, description, timestamps, identifiers, information about the primary contact (owner) and a link to access the plan directly. The information provided should be enough to allow a User or the system to make an informed decision about what specific plans to fetch in subsequent calls.

Access rules:
- When using a `client_credentials` access token, the API client can retrieve all of the publicly visible plans. If the API client is 'trusted' then they will be able to retrieve all plans.
- When using an `authorization_code` access token, the API client can retrieve the plans owned/co-owned by that user regardless of their visibility setting.

Note that in most situations the `dmp_id` in the response will be the URL of the plan within the API. If the plan happens to have a DMP ID, the URL will be that DMP ID (e.g. `{ "type": "doi", "identifier": "https://doi.org/10.1234/12345.abc" }`). 

The API client should instead use the `dmproadmap_links` entries to determine how to access the plan via the API.

```shell
curl -v http://localhost:3000/api/v2/plans \
  -H "Accept: application/json" \
  -H "Authorization: Bearer cdmn2PW9W8w_yiaIprohLN7iDTTfVPNKNnLK1LT4how"
```

Example successful responses return an `HTTP 200 OK` (truncated to display one record):
```json
{
  "application": "dmptool-dev",
  "api_version": 2,
  "source": "GET /api/v2/plans",
  "time": "2021-04-16T09:43:16-07:00",
  "caller": "my_api_client",
  "code": 200,
  "message": "OK",
  "page": 1,
  "per_page": 20,
  "total_items": 1,
  "items": [
    { 
      "dmp": {
        "title": "Example DMP",
        "description": "This is the example DMP's abstract.",
        "language": "eng",
        "created": "2018-04-09T23:10:14Z",
        "modified": "2020-11-24T19:13:24Z",
        "ethical_issues_exist": "unknown",
        "dmp_id": { "type": "url", "identifier": "http://localhost:3000/api/v2/plans/123" },
        "contact": {
          "name": "Jane Doe",
          "mbox": "jane.doe@example.org",
          "affiliation": {
            "name": "Example University",
            "abbreviation": "EUniv.",
            "affiliation_id": { "type": "ror", "identifier": "https://ror.org/00000XX" }
          },
          "contact_id": { "type": "orcid", "identifier": "https://orcid.org/0000-0000-0000-0000" }
        },
        "dmproadmap_links": { 
          "get": "http://localhost:3000/api/v2/plans/123",
          "download": "http://localhost:3000/api/v2/plans/123.pdf" 
        }
      }
    }
  ]
}
```

### Fetching a single plan

The API Client can download the complete [RDA common metadata standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard) JSON record for a plan. 

The Access rules are the same as those described above for fetching the list of plans.

Note that the `dmproadmap_privacy` flag is included to inform the API client of whether or not an authorized request must be made to the associated `dmproadmap_links` -> `download` link. 

```shell
curl -v http://localhost:3000/api/v2/plans/123 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer cdmn2PW9W8w_yiaIprohLN7iDTTfVPNKNnLK1LT4how"
```

Example successful responses return an `HTTP 200 OK` (truncated to display one record):
```json
{
  "application": "dmptool-dev",
  "api_version": 2,
  "source": "GET /api/v2/plans/123",
  "time": "2021-04-16T09:43:16-07:00",
  "caller": "my_api_client",
  "code": 200,
  "message": "OK",
  "page": 1,
  "per_page": 20,
  "total_items": 1,
  "items": [
    { 
      "dmp": {
        "title": "Example DMP",
        "description": "This is the example DMP's abstract.",
        "language": "eng",
        "created": "2018-04-09T23:10:14Z",
        "modified": "2020-11-24T19:13:24Z",
        "ethical_issues_exist": "unknown",
        "dmp_id": { "type": "url", "identifier": "http://localhost:3000/api/v2/plans/123" },
        "contact": {
          "name": "Jane Doe",
          "mbox": "jane.doe@example.org",
          "affiliation": {
            "name": "Example University",
            "abbreviation": "EUniv.",
            "affiliation_id": { "type": "ror", "identifier": "https://ror.org/00000XX" }
          },
          "contact_id": { "type": "orcid", "identifier": "https://orcid.org/0000-0000-0000-0000" }
        },
        "contributor": [
          {
            "name": "Jane Doe",
            "mbox": "jane.doe@example.org",
            "role": ["http://credit.niso.org/contributor-roles/investigation"],
            "affiliation": {
              "name": "Example University",
             "abbreviation": "EUniv.",
             "affiliation_id": { "type": "ror", "identifier": "https://ror.org/00000XX" },
             "contributor_id": { "type": "orcid", "identifier": "https://orcid.org/0000-0000-0000-0000" }
           }, 
           {
             "name": "John Doe",
             "mbox": "john@another.org",
             "role": ["http://credit.niso.org/contributor-roles/data-curation"],
             "affiliation": {
               "name": "National University",
               "abbreviation": "MY-NU",
               "affiliation_id": { "type": "ror", "identifier": "https://ror.org/05hr6q169" }
             }
           }
         ],
         "project": [
           {
             "title": "Example DMP",
             "description": "This is the example DMP's abstract.",
             "start": "2021-04-16T12:57:52-07:00",
             "end": "2023-04-16T12:57:52-07:00",
             "funding": [
               {
                 "name": "National Funding Organization",
                 "funder_id": { "type": "fundref", "identifier": "https://doi.org/10.13039/000000000" },
                 "grant_id": { "type": "url", "identifier": "https://awards.example.org/123" },
                 "funding_status": "granted",
                 "dmproadmap_funding_opportunity_id": { "type": "other", "identifier": "32698" },
                 "dmproadmap_funded_affiliations": [
                   { 
                     "name": "National University",
                     "abbreviation": "MY-NU",
                     "affiliation_id": { "type": "ror", "identifier": "https://ror.org/05hr6q169" }
                   }
                 ]
               }
             ]
           }
         ],
        "dataset": [
          {
            "type": "dataset",
            "title": "Current measurements",
            "description": "<p>Tidal current data from the Straits of Gibralter</p>",
            "personal_data": "no",
            "sensitive_data": "no",
            "issued": "2021-06-17T00:00:00Z",
            "preservation_statement": "Q&A from the plan for questions with the 'Preservation' theme",
            "security_and_privacy": [
              { "title": "Ethics & privacy", "description": "Q&A from the plan for a question with the 'Ethics & Privacy' or 'Storage & Security' themes" }
            ],
            "data_quality_assurance": "Q&A from the plan for questions with the 'Data Collection' theme",
            "dataset_id": { "type": "other", "identifier": "22" },
            "distribution": [
              {
                "title": "Anticipated distribution for Current measurements",
                "byte_size": 1429365116108,
                "data_access": "embargoed",
                "host": {
                  "title": "Example Repository",
                  "description": "An example repository database for oceanographic data",
                  "url": "http://repo.example.org",
                  "dmproadmap_host_id": { "type": "url", "identifier": "https://www.re3data.org/api/v1/repository/r3d100011533" }
                },
                "license": [
                  { "license_ref": "http://spdx.org/licenses/EUPL-1.0.json", "start_date": "2021-06-17T00:00:00Z" }
                ]
              }
            ],
            "metadata": [],
            "technical_resource": []
          }
        ],
        "dmproadmap_template": { "id": 12, "title": "Example template" },
        "dmproadmap_related_identifiers": [],
        "dmproadmap_privacy": "private",
        "dmphub_subscribers": [],
        "dmproadmap_links": { 
          "get": "http://localhost:3000/api/v2/plans/123",
          "download": "http://localhost:3000/api/v2/plans/123.pdf" 
        }
      }
    }
  ]
}
```

### Downloading the plan PDF 

A PDF of the plan can be downloaded by using content negotiation. For example:
```shell
curl -v http://localhost:3000/api/v2/plans/123.pdf \
  -H "Accept: application/json" \
  -H "Authorization: Bearer cdmn2PW9W8w_yiaIprohLN7iDTTfVPNKNnLK1LT4how"
```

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
  "application": "dmptool-dev",
  "source": "GET /api/v2/plans/123",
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
  "application": "dmptool-dev",
  "source": "GET /api/v2/plans/",
  "time": "2020-02-07T14:04:01-07:00",
  "caller": "my_api_client",
  "code": 500,
  "message": "INTERNAL SERVER ERROR", 
  "total_items": 0, 
  "items": [],
  "errors": [], 
}
```

The DMPPTool administrator will need to check your logs to determine the root cause of these fatal errors.

## Authorization Code Scoping

Scopes provide us with a way to restrict what information an ApiClient is able to access on behalf of a User. An ApiClient must first be given permission to access specific scopes on the 'Api Clients' section of the UI. The API client must then specify the scopes they wish to access on behalf of the user when they request authorization. The user is presented with that list when they authorize the interaction.

The available scopes are:
- read_dmps - Allows the ApiClient to fetch the list of the user's plans, fetch a single plan, or download the PDF copy of a plan
- edit_dmps - Allows the API client to edit a user's plan (not yet implemented)
- create_dmps - Allows the API client to create a plan on the user's behalf. (not yet fully implemented - contributors and other data points are not added to the new plan)

Note that a user can revoke the authorization for an API client in its entirety. They cannot revoke individual scopes at this time. 

## Pagination

By default all endpoints return allow for pagination. You can specify the default and maximum allowable `per_page` in your `config/initializers/dmproadmap.rb` file. 

The API Client can specify the `page=[n]` and `per_page=[n]` values in the query string when they call the endpoint.

The JSON response will contain useful links that the caller can use to step through the pages and retrieve the full set of information:
```JSON
{
  "application": "dmptool-dev",
  "source": "GET /api/v2/templates",
  "time": "2020-02-07T14:04:01-07:00",
  "caller": "my_api_client",
  "code": 200,
  "message": "OK",
  "page": 2,
  "per_page": 20,
  "total_items": 58,
  "prev": "/api/v2/templates?page=1&per_page=20",
  "next": "/api/v2/templates?page=3&per_page=20",
  "items": [
    { "dmp_template": "<< See above for an example of the templates output >>" },
    { "dmp_template": "<< See above for an example of the templates output >>" }
  ]
}
```

## Doorkeeper Configuration

The bulk of the OAuth/Doorkeeper configuration is contained within the `config/initializers/doorkeeper.rb` file. This file retains all of the default Doorkeeper entries (commented out) to make it easier in the future to review and customize. This file defines all of the rules that Doorkeeper will use when handling calls to the `http://localhost:3000/oauth/` endpoints.

Some terminology:
- Application - Synonymous with API client, an external system that has been provided access to the API.
- Resource Owner - Synonymous with user, the individual user who has given authorization for the API client to access their data
- Scope - A tag that helps us define groups or levels of access. For example 'read_dmps' allows the caller to fetch the list of plans, single plans and download a plan PDF
- Grant Type - The type of access token being requested `client_credentials` or `authorization_code` in our situation.

The `apps/controllers/api/v2/base_api_controller.rb` has an initial `authenticate_request` callback that ensures that the Doorkeeper token was provided and is valid. 

The individual controllers have callbacks that define which Scopes are required for `authorization_code` access tokens (aka on a user's behalf).

Each controller has a corresponding policy that is used to determine what results are returned based on the API client and the user (aka Resource Owner).

## Further Reading

- [Nice overview of how OAuth works](https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc)
- [Excellent overview of the different OAuth grant types](https://alexbilbie.com/guide-to-oauth-2-grants/)
- [Doorkeeper gem documentation](https://github.com/doorkeeper-gem/doorkeeper)
