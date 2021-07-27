## API Authentication

DV Chain rest API uses JSON Web Tokens(JWTs) as access token to allow access to all the rest API. Generating an access token is a two step process. 

### Generating Refresh token

Refresh token is generated from your accounts on the web ui after completing the two factor authentication.

1.Navigate to accounts

![Accounts Page](https://i.imgur.com/8SjmP9l.png)

2. Complete two factor authentication.

![Twofactor authentication](https://i.imgur.com/32iYNyT.png)

3. Choose expiry for refresh token

![API Key and secret](https://i.imgur.com/Kkq2Bqc.png)

4. Generate Refresh token.

![Generate refresh token](https://i.imgur.com/RHrZKZB.png)


### Generating Refresh token
You can request a read only JWT that will only allow actions that will not modify, create, or delete objects.
To retrieve a read only token, include scope=readOnly in your query params. Your request URL will look like:

https://sandbox.trade.dvchain.co/api/v4/auth?scope=readOnly

The API expects for your JWT to be included in all API requests to the server in a header that looks like the following:

Authorization: bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c