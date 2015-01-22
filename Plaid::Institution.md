The institution flow returns either an array of category objects or one category object

```ruby
    category = Plaid.institution([institution_id])
```

Returns one institutions object

```ruby
    category = Plaid.institution
```

Returns all institutions defined by Plaid in an array of category objects

## Institution vars

Institution.id | String

Returns the id for this institution
___

Institution.name | String

Returns the name for this institution
___

Institution.type | String

Returns the type of this institution as defined by Plaid
___

Institution.has_mfa | String

Returns whether this institution requires multi factor authentication
___

Institution.mfa | Hash

Returns details about the required MFA for this institution