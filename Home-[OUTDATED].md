Welcome to the bpartners-api wiki!

# How to get an user access token?
So, we're going to show you how to retrieve and refresh an user access token with Swan.
## Prerequisites
- You have to create a project in the Swan's dashboard. If it isn't done, please follow this [link](https://docs.swan.io/). 
- You should register the redirect URL in the API Credential Menu.

## How to retrieve the token?
Even if we don't have any of these information now, let's just see what we have to do to retrieve the token. So we have to send a POST request via postman for example. This POST request will point to the link [https://oauth.swan.io/oauth2/token](https://oauth.swan.io/oauth2/token). This how you have to send the POST request:
- __On postman__

![image](https://user-images.githubusercontent.com/99728289/187443742-2814c1d8-8ab7-4eae-a160-eae97bec1500.png)

- __With cURL__
```
   curl -v -X POST <https://oauth.swan.io/oauth2/token> \\
     -d "code={YOUR_USER_AUTHORIZATION_CODE}" \\
     -d "client_id={YOUR_CLIENT_ID}" \\
     -d "client_secret={YOUR_CLIENT_SECRET}" \\
     -d "redirect_uri={YOUR_REGISTERED_URI}" \\
     -d "grant_type=authorization_code"
```
No matter what method you use to send the request, below is how the response should looks:
```
{
  "access_token": "{YOUR_USER_ACCESS_TOKEN}", //here is what we are searching for
  "expires_in": 3600,
  "id_token": "{YOUR_ID_TOKEN}",
  "refresh_token": "{YOUR_USER_REFRESH_TOKEN}",
  "scope": "openid offline",
  "token_type": "bearer"
}
```
Until now, we can fill the client_id and client_secret, and the registered URI. Then we have to get the AUTHORIZATION_CODE.

## Get the authorization code and the registered URI?
To get the AUTHORIZATION_CODE you should make an URL which look like this and send it to the user : 

`https://oauth.swan.io/oauth2/auth?response_type=code&client_id={YOUR_CLIENT_ID}&redirect_uri={YOUR_REGISTRATED_URI}&scope=openid%20offline%20idverified&state=kdqsjdlkjsqdlkqjsdlkjsqd`

Here is how you can build this URL with Postman:

![image](https://user-images.githubusercontent.com/99728289/187443083-106b5278-6c04-4aa0-a14d-52b2152072ac.png)

But there are many available query parameters for this URL :
 These following query parameters are mandatory:
- response_type=code : tells the authorization server that we are initiating the authorization code flow.
- client_id 
- redirect_uri
- scope=openid%20offline%20idverified :  tells the authorization server that the user would like to connect to Swan through the partner (scope openid) with continued access (scope offline) and that they need to verify their identity if not already done (scope idverified).
- state : to be re-transmitted in the query string when redirecting back to you

 These following query parameters are optional : 
- phoneNumber
- firstName
- lastName
- birthDate

These optional query parameters are used to avoid asking the customer about these information concerning them. But if if we use these parameters we should be really attentive because this data will be used to reset the pass code if the user forgets it.
When we send this URL to the user, he will be redirected to a web page which will ask his mobile phone number, so that the authentication will be with his phone (which is more secured).
- If the authorization process is carried out via a mobile phone, they are asked to validate the phone number through a 6 digit code sent by text message.
- If the authorization process is carried out via a desktop, the user will receive a link on their smartphone that will open their browser.

When the user approve that the link is really sent to him, he will be redirected to the redirect_uri. For instance, he will be redirected to this URL:

`https://{YOUR_REGISTRATED_URI}?code=dzojzd98dzyuouy987&state=kdqsjdlkjsqdlkqjsdlkjsqd`

The state value will be the same value that you initially set in the request. 
And the __code__ is the __AUTHORIZATION_CODE__.
## What to do in case of errors? (401 error: Unauthorized)
If you get an error, please verify if your code is not expired, and that your id_client is correct.
## How to refresh the token?
The token will expire so we have to refresh it for a continuous access. 
- __On Postman__

![image](https://user-images.githubusercontent.com/99728289/187445574-47b4d9b8-0c39-4b0f-8e3d-2c0d6070d291.png)

- __With cURL__

```
curl -v -X POST <https://oauth.swan.io/oauth2/token> \\
     -d "refresh_token={YOUR_REFRESH_TOKEN}" \\
     -d "client_id={YOUR_CLIENT_ID}" \\
     -d "client_secret={YOUR_CLIENT_SECRET}" \\
     -d "grant_type=refresh_token"
```
The response will look like this : 
```
{
  "access_token": "{YOUR_USER_ACCESS_TOKEN}",
  "expires_in": 3600,
  "id_token": "{YOUR_ID_TOKEN}",
  "refresh_token": "{YOUR_USER_REFRESH_TOKEN}",
  "scope": "openid offline",
  "token_type": "bearer"
}
```

So now, you know how to retrieve a token and how to refresh it. 

***
