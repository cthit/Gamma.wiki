The basic implementation of oauth2 can be found [here](https://www.oauth.com/oauth2-servers/access-tokens/authorization-code-request/). An example flow for Gamma, written in python can be found [here](https://github.com/cthit/Gamma-demos/blob/spa-python/backend/main.py). Gamma only uses the authorization code flow from Oauth2. The client-credentials flow has been replaced by an API key filter to make it easier to customize. 

![Authorization code flow](https://i.stack.imgur.com/20sbc.png)

Here's a basic list of how to connect to Gamma using Oauth2

1. Setup a local version of Gamma, 
2. Either create a new client, or set the ENV variable `IS_MOCKING_CLIENT` to `true` in `docker-compose.yml`. (Alternatively in `application.yml`)
3. Either 3.1 or 3.2
 + 3-1. Gamma generates a `Client Id`, and a `Client Secret` that corresponds to a redirect address.
 + 3-2. Using the ENV variables `DEFAULT_CLIENT_ID`, `DEFAULT_CLIENT_SECRET` and `DEFAULT_REDIRECT_URI` you can control each parameter
4. Store the variables you generated in your application. (Use a Docker ENV, it's easier and better for production use)
5. Make a call to `/api/oauth/authorize?response_type=code&client_id=<id>&redirect_uri=<redirect>`.
6. The user will be redirected to login page. 
7. Once authorization has been successful, The web browser will be redirected back to the `redirect address` associated with the `client id` together with a code in the url. extract this code and store it.
8. Make a call to `/api/oauth/token?client_id=<client_id>&client_secret=<client_secret>&grant_type=authorization_code&code=<code from 7>&redirect_uri=redirect_uri`
Tothether with the header `Authorization: Basic <Base64encode(<client_id>:<client_secret>)>`
9. You recieve a JWT token from Gamma, save this in the backend. Now You are basically done, use this token in the header as `Authotization: Bearer <JWT token>`