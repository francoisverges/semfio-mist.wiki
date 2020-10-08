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

Feel free to modify the `config-example.json` file and rename it to `config.json` and place it in the same directory as the script file.
Make sure that you set the proper variables in this config.json file before running the script.


## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-mist.git`

Then you can navigate to the script directory:
`cd semfio-mist/client-rssi`


## Usage
In order to use the script, all you have to do is the following:

```python client-rssi.py```

Here is an example of the output will be able to see:
```

```

The following metrics are monitored:
* Local Client MCS Index (Reported by local NIC)
* Local Client RSSI (Reported by local NIC)
* Local Client Tx Data Rate (Reported by local NIC)
* Mist Client RSSI (Reported by Mist Cloud)
* Mist Client Tx Data Rate (Reported by Mist Cloud)
* Channel Utilization (Reported by Mist Cloud)

In order to stop the monitoring and stop the script, simply press on the following keys: `ctrl-c`
