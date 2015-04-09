Configure the gem with your customer id, secret key, and the environment path you would like to use.

```ruby
Plaid.config do |p|
    p.customer_id          = 'test_id'
    p.secret               = 'test_secret'
    p.environment_location = 'https://tartan.plaid.com/'
end
```

