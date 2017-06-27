For OAuth2, you will want to follow the [Explicit Grant Flow](https://developer.yahoo.com/oauth2/guide/flows_authcode/) if you are building a server-side application that will want direct access to the Fantasy APIs on a user's behalf. We have provided an example PHP script demonstrating this flow, implemented with simple Curl calls. The important steps are:

1. [Create a YDN application](https://developer.yahoo.com/apps/create/)
    - Choose an "Installed Application"
    - Provide a Description (you can leave other fields blank)
    - In the "API Permissions" section, choose "Fantasy Sports" and select either Read or Read/Write permissions.
    - Hold onto your Client ID and Client Secret
    - ![Create Application](https://user-images.githubusercontent.com/1022875/27598612-e6c91f68-5b1a-11e7-9e2a-6a16c01bf876.png)

2. [Build Authorization URL](https://developer.yahoo.com/oauth2/guide/flows_authcode/#step-2-get-an-authorization-url-and-authorize-access)
    - You will want to send users to the `request_auth` endpoint. You can construct this yourself and send users to it directly. You will not need to make any external calls to YDN at this step.
    - If you set the `redirect_uri` to `oob`, users will be directed to a page hosted by YDN that will provide the authorization code. They can then provide that authorization code back to your application.
    - ![request_auth endpoint after logging in](https://user-images.githubusercontent.com/1022875/27598611-e57bc822-5b1a-11e7-8243-335830f27cf8.png)
    - ![OOB page w/ authorization code](https://user-images.githubusercontent.com/1022875/27598610-e3df0fec-5b1a-11e7-9557-60e36116b9d9.png)

3. [Get Access Token](https://developer.yahoo.com/oauth2/guide/flows_authcode/#step-4-exchange-authorization-code-for-access-token)
    - Using the authorization code, you will `POST` to the `get_token` endpoint to retrieve an access token. This access token will need to be appended to all Fantasy API requests as an `Authorization` header.
    - You will also receive a refresh token that can be used to refresh your access without needing a user to go through the authorization flow.

4. [Make Fantasy API request](https://developer.yahoo.com/oauth2/guide/apirequests/)
    - When you make your request to the Fantasy APIs, you will need to send an `Authorization` header that includes the access token.
