# Introduction


1. Install the azure-cli using brew

```
# For OSX Users
# other platforms see https://docs.microsoft.com/nl-nl/cli/azure/install-azure-cli?view=azure-cli-latest

brew update && brew install azure-cli

```



2. Login to your (personal) Azure tenant. Executing the below cli command should open a new browser window to pick the apropriate Azure/Microsoft account.

```
az login
```

After succesfully logging the CLI output should show a message that looks like the following:

```
You have logged in. Now let us find all the subscriptions to which you have access...
[
  {
    "cloudName": "AzureCloud",
    "homeTenantId": "<tenant>",
    "id": "<id>",
    "isDefault": true,
    "managedByTenants": [],
    "name": "Free Trial",
    "state": "Enabled",
    "tenantId": "<tenant>",
    "user": {
      "name": "<your_email>",
      "type": "user"
    }
  }
]
```