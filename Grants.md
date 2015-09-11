OAuth2 it's a flexible standard that can be used in many different possible situations. This also includes the granting system, which support many different types.

This library accepts the four main grants defined in the OAuth2 standard:

* Authorization Code
* Implicit
* User Credentials
* Client Credentials

Also includes an additional grant defined in the stantard:

* Refresh token

Additionally there is also included another grant still not standarised:

* JWT Bearer

Also it's possible to define new grants type manually implementing the interfaces provided by the module.

This page describes each of the defined grants and their use cases:

## Authorization Code ([section 4.1](http://tools.ietf.org/html/rfc6749#section-4.1))

It's the grant that people think of when talking about OAuth (it can be said that is the "standard" grant). 

It implements 3-Legged OAuth and involves the user granting the client an authorization code, which will be exchanged for an Access Token.

Probably you'll have seen this implementation in webs where you have the possibility of signing up using accounts of third party applications like Facebook, Twitter or Google.

In this grant the access token is kept private from the resource owner.


## Implicit ([section 4.2](http://tools.ietf.org/html/rfc6749#section-4.2))

