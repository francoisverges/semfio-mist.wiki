## Caution / Warning
Executing this script might disconnect any client devices currently connected to the AP you rename!
Please make sure that no clients are connected to the APs before executing this script against your infrastructure.

Only macOS client devices are supported here!


## Prerequisites
This script require you to have the following modules installed in your Python environment:
* requests
* semfio-mist

If the modules are not installed, run the following command to install it: `pip install requests semfio-mist`


## Configurations
The `config.json` file is used to configure the following settings:
* Your Mist Organization information:
     * Organization ID
     * Your Mist API Token
* Your Mist Site information:
     * Site ID
* Your Client device information
     * Client device MAC address

Here is an example:
```
{
  "org_id": "<your-org-id>",
  "token": "<your-mist-api-token>",
  "site": {
    "id": "<your-side-id>"
  },
  "clients": {
    "mac": "<client-mac-address>"
  }
}
```