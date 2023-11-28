
## Bearer token 🧸

To use the utilities, you need to provide a valid API key as your `Bearer` token to be able to make requests.

This token acts as a username:password combination to ensure that we have the privilege to perform actions on the account.
API keys are personal, and all actions performed with the utilities _will_ be linked to the user who created it.

**To generate an API key, follow these steps:**

1. Go to [app.rackbeat.com/settings/api](https://app.rackbeat.com/settings/api).
2. Click the `Create new` button.
3. Give the API key a fitting name.
4. Confirm the creation of the new API key by clicking `Create new`.

After generating the API key, you will receive a base64url encoded JSON key, which should look like this:

![It should provide you a [base64url encoded json](https://www.rfc-editor.org/rfc/rfc7519#3.0) key like so](image.png)  
It should provide you with a [base64url encoded json](https://www.rfc-editor.org/rfc/rfc7519#3.0) like this (no worries, this isnt an active key)

Please note that the API key will not be displayed again, so make sure to store it properly.