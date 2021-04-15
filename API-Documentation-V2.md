# API V2 Documentation

## Overview

The V2 API has been upgraded to use the [Doorkeeper gem](https://github.com/doorkeeper-gem/doorkeeper). Doorkeeper works with the existing Devise gem and provides us with a community managed solution for managing our API authentication and authorization. It follows conventional OAuth2 standards which means that it will be easier for external applications to integrate with a DMPRoadmap system because they can standard Oauth packages that are relevant to their own codebases. For example: the [Oauth2 gem for ruby](https://github.com/oauth-xx/oauth2) and [python-oauth2](https://pypi.org/project/python-oauth2/).
 
Note that while much of the functionality to fetch Templates and Plans is the same between V1 and V2, the methods in which an API Client authenticate and retrieve an access token have changed.

## Authentication

**Users:** 
Researchers and Organizational Administrators can access the API using their email address and API token. API tokens can be found on the User's profile page on the 'API' tab. Once you have acquired your 


An API Client can also request access to a User's data via OAuth. See the OAuth2 section below for further details on this interaction

## OAuth2

A detailed discussion of OAuth2 is beyond the scope of this wiki article. Instead we will only focus on DMPRoadmap's specific implementation.


## Scopes

Scopes are not applicable to API v0 or v1. By default all API Clients have access to the 'Public' scope. The public scope allows the client to access the template list and any publicly visible plans (and organisationally visible plans if they are associated with an organisation). The scopes listed above will allow the client to authorize individual users and perform the specified action on their behalf. For example if the external system wants to attach dataset DOIs to a user's plan then you would need to enable the 'Read DMPs' and 'Edit DMPs' scopes.

## Further Reading

  # OAuth2 associations (provided throuugh the Doorkeeper gem https://github.com/doorkeeper-gem/doorkeeper)
  # Please refer to the following for general info on how Oauth works (its complicated):
  #   https://alexbilbie.com/guide-to-oauth-2-grants/
  #   https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc