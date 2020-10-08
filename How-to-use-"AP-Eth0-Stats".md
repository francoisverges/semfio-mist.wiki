## Caution / Warning
Executing this script might disconnect any client devices currently connected to the AP you rename!
Please make sure that no clients are connected to the APs before executing this script against your infrastructure.


## Prerequisites
This script require you to have the following modules installed in your Python environment:
* requests

If the modules are not installed, run the following command to install it: `pip install requests`


## Configurations
The `config.json` file is used to configure the following settings:
* Your Mist Organization information:
     * Organization ID
     * Your Mist API Token
* Your Mist Site information:
     * Site ID

Here is an example:
```
{
  "api": {
    "org_id": "<org_id>",
    "token": "<token>",
    "mist_url": "https://api.mist.com/api/v1/"
  },

  "site": {
    "id": "<site_id>"
  }
}
```

Feel free to modify the `config-example.json` file and rename it to `config.json`.
Make sure that you set the proper variables in this config.json file before running the script.


## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-mist.git`

Then you can navigate to the script directory:
`cd semfio-mist/Eth-Stats`


## Usage
In order to use the script, all you have to do is the following:

```python ap-eth0-stats.py config.json```

Here is an example of the output will be able to see:
```
** Getting Eth0 Stats...

AP Name       AP Model    Up Time      Last Seen    Tx Bps    Rx Bps    Eth0 Speed    Eth0 Tx    Eth0 Rx    Eth0 Errors
------------  ----------  -----------  -----------  --------  --------  ------------  ---------  ---------  -------------
SemFio-AP-04  AP41        14d 22h 17m  15:32:55     0.0 B     0.0 B     1000          26.99 GB   91.72 GB   0
SemFio-AP-02  AP41        1d 0h 54m    15:33:02     0.0 B     0.0 B     1000          242.44 MB  1.06 GB    0

** Time to run: 1.03 sec
```

This script will retreive the following information for each AP part of the site:
* AP Name
* AP Model
* AP UP time
* AP Last seen time
* AP Tx Bps
* AP Rx Bps
* AP Eth0 Speed
* AP Eth0 Tx
* AP Eth0 Rx
* AP Eth0 Errors
