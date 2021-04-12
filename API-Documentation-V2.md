# OAuth2

# OAuth2

## Overview

## Scopes

Scopes are not applicable to API v0 or v1. By default all API Clients have access to the 'Public' scope. The public scope allows the client to access the template list and any publicly visible plans (and organisationally visible plans if they are associated with an organisation). The scopes listed above will allow the client to authorize individual users and perform the specified action on their behalf. For example if the external system wants to attach dataset DOIs to a user's plan then you would need to enable the 'Read DMPs' and 'Edit DMPs' scopes.

## Further Reading

  # OAuth2 associations (provided throuugh the Doorkeeper gem https://github.com/doorkeeper-gem/doorkeeper)
  # Please refer to the following for general info on how Oauth works (its complicated):
  #   https://alexbilbie.com/guide-to-oauth-2-grants/
  #   https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc