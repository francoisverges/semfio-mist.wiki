## Caution / Warning
Executing this script might disconnect any client devices currently connected to the AP you rename!
Please make sure that no clients are connected to the APs before executing this script against your infrastructure.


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

Here is an example:
``` json
{
  "org_id": "<your-org-id>",
  "token": "<your-mist-api-token>",

  "site": {
    "id": "<your-site-id>",
  }
}
```

Feel free to modify the `config-example.json` file and rename it to `config.json` and place it in the same directory as the script file.
Make sure that you set the proper variables in this config.json file before running the script.

