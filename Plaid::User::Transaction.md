This library returns an array of transaction objects for a validated user.

User::Transaction.id | String

The id for this transaction defined by Plaid.
___

User::Transaction.account | String

The account ID to which this transaction belongs
___

User::Transaction.date | Date

The date of this transaction
___

User::Transaction.amount | String

The amount this transaction was worth
___

User::Transaction.name | String

The name attached to this transaction
___

User::Transaction.meta | Hash

Meta data returned from the institution
___

User::Transaction.location | String

The location of the transaction
___

User::Transaction.pending | String

Defines if this transaction is pending clearance
___

User::Transaction.category | Hash

The category information for this transaction determined by Plaid