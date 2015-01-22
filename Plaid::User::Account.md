This library returns an array of account objects belonging to the authenticated user. Below is the documentation outlining this object.

_Note: Account.numbers will return a string ('Upgrade user to access routing information for this account') if the user has an incorrect permission level._

User::Account.name | String

The name of the account
___

User::Account.available_balance | Float

The available balance for this account
___

User::Account.current_balance | Float

The current balance for this account
___

User::Account.institution_type | String

The type of account for this account
___

User::Account.meta | Hash

Various extra data sent by the institution for this account
___

User::Account.numbers | Hash

Data sent from the Plaid Auth API which defines routing numbers and wire numbers. See [Plaid.com/docs/#auth](https://plaid.com/docs/#auth) for more information.