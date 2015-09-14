## Overview

It's a grant type used when the client request access to the OAuth2 resource server using only the client credentials (Client id and client secret password in case it's not a public client) to request for an access token.

This grant it's adecuated for machine-to-machine authentication and should only accept trusted clients.

## Use Cases

* Machines or cronjobs performing maintenance tasks over API.
* Service calls.
* Calls on behalf of the user who created the client.


## Default configuration

By default the library will use the module PDO storage, that will be pointing to the database table `oauth_clients` accessing the following fields:

* **client_id:** (string, required) String credentials that will be used to identify the client.

* **client_secret** (string, optional) Field that, if not null, will mark that client as a "non public" and make its use as required. This serves as a password field to improve the security access for specific tasks in the resource servers, like CRUD or accessing vital information.

* **grant_types** (string, required) Granting types that the system will allow for that client separated by the space char. **Must have the client_credentials string if you want to be able to use this granting type for this client.**

* **scope** (string, optional) Scopes in which the client will have access in the resource servers. There can be several defined at the same time, each of one must be separated by the space char.

* **user_id** (integer, optional) Id linked to the user id of your system (in case you have a defined user management application). This way it's a simple task to link Clients with their respective users.

There are more fields in the table, but there are used by other granting types.

## Extending the storage behavior
(how to make a model to change the regular storage)

## Example request