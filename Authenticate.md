## Basic Authentication

The authentication flow is used to give you access to the Plaid API for one instance of a user.

```ruby
  user = Plaid.auth([api-access-level],[username],[password],[type])
```

Use 'auth' for Plaid Auth (see: https://plaid.com/docs/#auth for more information).

Use 'connect' for Plaid Connect (see: https://plaid.com/docs/#connect).

When a user is successfully authenticated you will receive a user object with fields based on the API Access Level requested. See [Plaid.com/docs/#mfa-auth](https://plaid.com/docs/#mfa-auth) for more information.

## Multi Factor Authentication

Various institutions require several rounds of authentication. These can be either selection based, code based, or other. You can see which institutions require authentication at [Plaid.com/docs/#institutions](https://plaid.com/docs/#institutions) or by using the _get_institutions_ call built into this library.

If the initial authentication requires MFA, the library will return 'Requires further authentication' under the Accounts and Transactions. You should then call the _mfa_authentication_ instance method.

```ruby
    Definition: 
      
       Plaid::User.mfa_authentication([mfa-response],[institution-code])
    
    Example)
       
       mfa_user.mfa_authentication('tomato','bofa')
```

The result will either return another 'Requires further authentication' string, raise an exception, or return the user with the payload requested from the API.