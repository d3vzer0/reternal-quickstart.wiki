# Getting started

## Pre-Requirements
### OpenID Connect/OAUTH2 Provider
Reternal does not contain a built-in user management but rather relies on OpenID Connect via existing identity providers whom are much better at implementing secure IAM. There are a few free options that you can use to get started, the example below uses the free tier of Microsoft Azure using Azure Active Directory (providers as Okta or Auth0 will also work).

1. Login to Azure @ https://portal.azure.com
2. Search for Azure Active Directory at the top search bar and select the correct app
![](https://user-images.githubusercontent.com/34250156/86946716-15c28900-c14b-11ea-988c-a1d920cc69dd.png)
3. Inside the Azure Active Directory page, look for the 'App Registrations' button on the left navigation menu
![](https://user-images.githubusercontent.com/34250156/86946767-283cc280-c14b-11ea-913d-7660dbd99a9a.png)
4. Fill in the required fields matching your environment. Make sure to select the 'Single-page Application (SPA)' option at the Redirect URI. The URI itself should always point to the login page @ http(s)://<your_ip_or_domain>/login.
![](https://user-images.githubusercontent.com/34250156/86946867-4acedb80-c14b-11ea-8781-e73f2ee18af3.png)
5. After the app has been created you should be redirect to the app overview page. Copy the 'Application client ID' and the 'Directory Tenant ID'. These values will be used for the UI and can be considered public.
![](https://user-images.githubusercontent.com/34250156/86947331-ee1ff080-c14b-11ea-99b9-c5630340cd15.png)

### Modifying the UI config
Using the previously created Azure app the UI's config will have to be modified. Use the docker-compose to mount config.json (example below) to the correct path at /usr/share/nginx/html/statics/config.json (still busy with creating a custom entrypoint that does this based on env).

```
{
  "backend": "http://<ip_and_port_of_backend>/api/v1",
  "oauth2": {
    "authority": "https://login.microsoftonline.com/<your_tenant_id_here>/v2.0/",
    "url_auth": "https://login.microsoftonline.com/<your_tenant_id_here>/v2.0/authorize",
    "client_id": "<your_client_id_here>",
    "redirect_uri": "http://<your_frontend_ip_or_domain_here>/login",
    "response_type": "code",
    "scope": "openid profile email"
  }
}
```
### Modifying the Backend Config
TODO, this requires you to create an app secret to validate the access token