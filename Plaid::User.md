# User Methods & Vars

## Vars

User.accounts | Array

An array of account objects belonging to this user
___

User.transactions | Array

An array of transaction objects belonging to this user
___

User.permissions | Array

An array of the api permissions currently granted to this user
___

User.access_token | String

The access token used for back-end communication & identification with the Plaid API.

## Methods

User.upgrade(api_level)

Upgrades the user to all access for the Plaid API. Use 'info', 'connect', or 'auth' to upgrade to the api-level needed.
___

User.get_connect

Returns the transactions and accounts for a user using the connect API into the User Object. See https://plaid.com/docs/api/#retrieve-transactions.
___

User.get_auth

Returns the accounts and account numbers from the auth API into the User Object. See https://plaid.com/docs/api/#retrieve-data.

___

### Version >= 1.2

User.get_info 

Returns the information for a user from the info API into the User.info var. 

___

User.info:

Hash containing user information gathered from get_info or initial add_user call.

___

User.update_balance

Updates the users accounts to the current balance returned by Plaid. 