The category flow returns either an array of category objects or one category object

```ruby
    category = Plaid.category([category-id])
```

Returns one category object

```ruby
    category = Plaid.category
```

Returns all categories defined by Plaid in an array of category objects

## Category vars

Category.type | String

Returns the type of category
___

Category.hierarchy | Hash

Returns the meta data for a category
___

Category.id | String

Returns the id for a category defined by Plaid