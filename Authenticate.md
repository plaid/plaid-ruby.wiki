## Basic Authentication

The authentication flow is used to give you access to the Plaid API for one instance of a user. It is referred to as AddUser in both levels of API access and has been abstracted as one flow for the purposes of this library. 

```ruby
  user = Plaid.add_user([api-access-level],[username],[password],[type],[optional extra parameters])
```
The last parameter is optional and used for certain institutions that require extra information passed in the initial authentication (ex: USAA requires a Pin to be passed in addition to a username and password).  

Use 'auth' for Plaid Auth (see: https://plaid.com/docs/#auth for more information).

Use 'connect' for Plaid Connect (see: https://plaid.com/docs/#connect).

User 'info' for Plaid Info (public documentation coming soon!)

When a user is successfully authenticated you will receive a user object with fields based on the API Access Level requested. **Always check the parameter Plaid::User.api_res for more info about the api call.**

See [Plaid.com/docs/#mfa-auth](https://plaid.com/docs/#mfa-auth) for more information.

## Multi Factor Authentication

Various institutions require several rounds of authentication. These can be either selection based, code based, or other. You can see which institutions require authentication at [Plaid.com/docs/#institutions](https://plaid.com/docs/#institutions) or by using the _get_institutions_ call built into this library.

If the initial authentication requires MFA, the library will return 'Requires further authentication' to **Plaid::User.api_res**. 

You should then call the _mfa_authentication_ instance method.

```ruby
    Definition: 
      
       Plaid::User.mfa_authentication([mfa-response],[institution-code])
    
    Example)
       
       mfa_user.mfa_authentication('tomato','bofa')
```

After running this method with the user credentials either an exception will be raised if the wrong password is entered, or **#User.api_res** will be updated with either 'Request further authentication' for more rounds of MFA, or 'success' and the user object will be loaded with the proper methods and parameters.

### Code Based MFA

To request code based multi-factor authentication pass **{list:true}** as an option into the initial authentication call. 

```ruby
  user = Plaid.add_user('connect','plaid_selections', 'plaid_good','citi',{list: true})
```

This will return a hash containing MFA selections on success. 

```ruby
  puts user.pending_mfa_questions
  {"type"=>"list", "mfa"=>[{"mask"=>"xxx-xxx-5309", "type"=>"phone"}, {"mask"=>"t..t@plaid.com", "type"=>"email"}], "access_token"=>"test"}
```

Select the method using User#select_mfa_method(method,type)

```ruby
  user.select_mfa_method({mask:'xxx-xxx-5309'},'chase')
```

Finally, authenticate the user using User#mfa_authentication(answer,type)

```ruby
  user.mfa_authentication(1234,'chase')
```

This will return the user object filled with the new accounts. 

See https://plaid.com/docs/#mfa-authentication for more information. 

