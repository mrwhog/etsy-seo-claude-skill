# Etsy API v3 OAuth2 Authentication Flow

To access the Etsy API v3, you must use OAuth2 for authentication. This document outlines the authentication flow and token management required to interact with the API.

## 1. Register Your Application
- Go to the [Etsy Developer Site](https://www.etsy.com/developers/register) and register your application. This will give you client credentials (Client ID and Client Secret).

## 2. Authorization Code Grant Flow
The OAuth2 flow for the Etsy API utilizes the Authorization Code grant type. The flow can be summarized in the following steps:

### Step 1: Redirect User for Authentication
- Redirect the user to the following URL to authorize your application:
  
```
https://openapi.etsy.com/v3/public/oauth/connect?client_id={your_client_id}&redirect_uri={your_redirect_uri}&response_type=code&scope={scope}
```
- Replace `{your_client_id}`, `{your_redirect_uri}`, and `{scope}` with your application's client ID, the URI to redirect after authorization, and the permissions your application requires.

### Step 2: User Grants Permission
- The user will be prompted to grant permission to your application. If they accept, they will be redirected back to your specified `redirect_uri` with an authorization code.

### Step 3: Exchange Authorization Code for Access Token
- Once you have the authorization code, make a POST request to exchange the code for an access token:

```
POST https://openapi.etsy.com/v3/public/oauth/token

Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code={authorization_code}&redirect_uri={your_redirect_uri}&client_id={your_client_id}&client_secret={your_client_secret}
```

- Replace `{authorization_code}`, `{your_redirect_uri}`, `{your_client_id}`, and `{your_client_secret}` with the respective values.

### Step 4: Receive Access Token
- The response will contain the access token and refresh token:
```json
{
  "access_token": "{access_token}",
  "refresh_token": "{refresh_token}",
  "expires_in": 3600
}
```

## 3. Token Management
- The access token is valid for a limited time (specified in `expires_in`). After expiration, use the refresh token to obtain a new access token without the need for user intervention.

### Refreshing Access Tokens
- To refresh your access token, make a POST request:
```
POST https://openapi.etsy.com/v3/public/oauth/token

Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token={refresh_token}&client_id={your_client_id}&client_secret={your_client_secret}
```

### Store Tokens Securely
- Ensure that both access and refresh tokens are stored securely, as they provide direct access to the user's account.

## Conclusion
Using the OAuth2 authentication flow allows your application to securely access the Etsy API on behalf of the user. Make sure to handle token management and storage properly to ensure a seamless user experience.
