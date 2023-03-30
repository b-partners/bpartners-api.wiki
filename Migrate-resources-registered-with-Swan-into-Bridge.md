You can refer to AWS SSM (Parameter Store) to identifiy appropriate Cognito user pool and Bridge credentials mentioned below.

# Authenticate with Cognito and retrieve account and transactions from database (1)
- Check user's email.
If user entity does not still have an email or have a bad associated email, change it.

- Create an user in the correct Cognito user pool using the provided email earlier, if not exists.

- Make sure you have already been authenticated to your dashboard through Swan authentication before using Cognito.

# Authenticate with Cognito and retrieve account and transactions from Bridge (2)

- Create a new user to Bridge through API. You can do it manually ([https://docs.bridgeapi.io/reference/create-a-user](https://docs.bridgeapi.io/reference/create-a-user))or use the `BridgeAPI.createUser` method and run it locally in the `BridgeIT`. Don't forget to persist the provided `password` and the returned `uuid` in the database.  
⚠️ Note ! For now, our API does not implement users creation. When it will be done, you can ignore the process earlier. ⚠️

- Create a bank connection to Bridge through API. It is called `Item` in the Bridge context. You can do it manually ([https://docs.bridgeapi.io/reference/connect-an-item](https://docs.bridgeapi.io/reference/connect-an-item)) or use the `BridgeAPI.initiateBankConnection` method and run it locally in the `BridgeIT`.  
Follow the returned link and terminate the process, you should be redirected to our dashboard once it will be done.  
⚠️ Note ! For now, our API does not implement bank connection initiation. When it will be done, you can perform easier ⚠️