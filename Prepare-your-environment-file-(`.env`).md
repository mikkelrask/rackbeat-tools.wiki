## Create API Key/Bearer token 🧸

To use the utilities, you need to provide a valid API key as your `Bearer` token to be able to make requests.

This token acts as a username:password combination to ensure that we have the privilege to perform actions on the account.
API keys are personal, and all actions performed with the utilities _will_ be linked to the user who created it.

**To generate an API key, follow these steps:**

1. Go to [app.rackbeat.com/settings/api](https://app.rackbeat.com/settings/api).
2. Click the `Create new` button.
3. Give the API key a fitting name.
4. Confirm the creation of the new API key by clicking `Create new`.

After generating the API key, you will receive a base64url encoded JSON key, which should look like this (no worries, this isnt an active key):

![It should provide you a [base64url encoded json](https://www.rfc-editor.org/rfc/rfc7519#3.0) key like so](https://github.com/mikkelrask/rackbeat-tools/blob/main/image.png)

Please note that the API key will not be displayed again, so make sure to store it properly.


## Add API key to your environment file

To make sure that you don´t have to edit and save all utils with the correct Bearer token on each run, an environment file has been created, which all utilities then refers to, when looking for the API key.

To use the API key in your Python project, follow these steps:

1. Locate the `.env` file in the root folder of your project.
2. Copy and paste the generated API key between the quotes of the `BEARER_TOKEN`, like this:

```json
BEARER_TOKEN="eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJhdWQiOiIzIiwianRpIjoiYzRhODIwNWRiNTJlMGU3NGVkODRhNjk0MjY4YWE4MDQ5MDQzNzY2MTFlNWQ5YmU3ZDVlMTY2NGQ2ZDgzMGQ2ODNiNzc5ZDA3MTgxZWE0NjIiLCJpYXQiOjE2ODc1OTc3MjAuMjc3MDMzLCJuYmYiOjE2ODc1OTc3MjAuMjc3MDM3LCJleHAiOjIwMDMyMTY5MjAuMjY1Mzk2LCJzdWIiOiIxNTM1NSIsInNjb3BlcyI6W119.DY_cZP-bpRZTGVOEAZwehmuSWsZVozSfW8QPeMZyVveeTvzB6TML9TkNRut_fYjiJ5uQvsN7MQcv7XjSiRnCT89Latx70Cq1qGqf6BtEVWwvMlO90nWwL7LBfCOwHADQMyRMsBEOpMKXfPiTSbY6CAYAEhn26BCfsi24Qh_1xSb-wMhqxaHkk2_9S9nh8KXlxpbDVCrpGMS04aUVcVudzVztSbjoIjNlsCPO8H8TD4VfqcV9zbKQy3IAe-1eUPTdilQaty2vbK-vl0qsSLvIT32SiY-fAtTu8Ya7_x5xZKG5Hpfw1ol1PBjHfrD2NH1xqLacCyGmynna7HAAFV5xNoNKhoP-tHvh1ZW0PnJP5iXHr9O0FYEidIqm0YSwqP7V43O1m1hkRnnvfEFxwZMwya8W81f1JbmDJSOUv2iKnbKAR4lUvmggpAB7S4OvRUWD5_V8uScyVynDO07CJKfwEhKttfKpAbAzQeHBCtYqa5HdpGpy4vRqfvm4rGeA2VNAEtz1uV4KT-Dw9dIwYMb20sGw2Vm-vNvx3-qNlJq2WJlTaCd5gnajN3TS8ZjATMrTdylbLXmj9cuJFf0N8nBL8C_IfkYGXgwWez_XrF6Wq43NFgeY69N1cFrX7K-b--9ZKUoZU5He0y7FrTraXKXfdOviu2Z7hSXDPejtJXhrhZI"
(no worries, this is **not** an active key)
```

Next up, you need to give the `IMPORT_FILE` a value.

This one doesn't always apply, but rather depends on what action you need. But if you're using a script that parses a CSV file, this is where you set it!
With your `.env` open, set the path in quotes to your CSV-files relative path of the project root.

```example
IMPORT_FILE="./product-updates.csv"
```

where you obviously need to change `product-updates.csv` with your file name.

3. Save the file.

And you're good to go! 