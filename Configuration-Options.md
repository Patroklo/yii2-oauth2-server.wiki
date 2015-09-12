This are the configuration options available in the module that will define the behavior of the OAuth2 server.

## `enforce_state`
**type:** boolean

**default:** true

Enforces the use of the ``state`` parameter while checking for an `Authorize Code` in the Authorization Code Granting. 

## `allow_implicit`
**type:** boolean

**default:** false

Defines the allowance of Implicit Granting type in the system.

## `require_exact_redirect_uri`
**type:** boolean

**default:** true

Determines if the controller should require an exact match on the "redirect_uri" parameter while checking for an `Authorization Code` in the Authorization Code Granting.