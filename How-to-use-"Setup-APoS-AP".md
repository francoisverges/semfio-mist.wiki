## Prerequisites
This script require you to have the following modules installed in your Python environment:
* requests

If the module is not installed, run the following command to install it: `pip install requests`


## Configurations
The `config.json` file is used to configure the following settings:
* Your Mist API settings:
     * Organization ID 
     * Mist API Token
* Settings related to the new Mist Site created for the APoS survey:
     * Name
     * Timezone
     * Country
     * Address
     * Coordinates
* Configurations of the 2.4GHz radio settings:
     * SSID Name
     * Channel
     * Tx Power (dBm)
* Configurations of the 5GHz radio settings:
     * SSID Name
     * Channel
     * Tx Power (dBm)
* Configuration of the AP
     * AP MAC Address (can be found at the back of the AP)
     * AP Name
     * AP Claim Code (can be found at the back of the AP)

Here is an example:
``` json
{
  "api": {
    "org_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "token": "ApUYc...hsO",
    "mist_url": "https://api.mist.com/api/v1/"
  },

  "site": {
    "name": "APoS-SemFio",
    "timezone": "America/Toronto",
    "country_code": "CA",
    "address": "London, ON, Canada",
    "lat" : "42.984923",
    "lng" : "-81.245277"
  },

  "24ghz": {
    "ssid": "Survey-2.4",
    "channel": "6",
    "tx-power": "8"
  },

  "5ghz": {
    "ssid": "Survey-5",
    "channel": "48",
    "bandwidth": "20",
    "tx-power": "14"
  },

  "ap": {
    "mac": "aabbccddeeff",
    "name": "Survey-AP",
    "claim-code": "XXXXX-XXXXX-XXXX"
  }
}
```

Make sure that you set the proper variables in this config.json file before running the script.



## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-mist.git`

Then you can navigate to the script directory:
`cd semfio-mist/Setup-APoS-AP`




## Usage
_Note: Before launching the script, make sure that the Access Point you want to configure is connected to the network and has internet connectivity_
![Mist AP](https://www.cleartosend.net/wp-content/uploads/2020/04/mistap.jpg)

_Note: take a look at this video that explains how to use this script: [https://youtu.be/nUr5kQOZbIE](https://youtu.be/nUr5kQOZbIE)_

In order to use the script, all you have to do is the following:

```python setup-apos.py config.json```

Here is what the output will look like if the AP is brand new out of the box:
```
** Setting up APoS AP

APoS-SemFio site was created.				SITE ID=9ba73ebb-0547-450a-bda3-4b346dbf0837
Survey-2.4 WLAN was created.				WLAN ID=04adbca0-8e33-416b-bda3-b14c85e22a54
Survey-5 WLAN was created.				WLAN ID=0431bfdf-e1cc-4df5-9dfc-0bc45e7d62e4
5c5b35cf06df AP has been claimed to org.		ORG ID=22bfc07a-8591-432e-8825-92593049db0d
Survey-AP has been assigned to APoS site.		SITE ID=9ba73ebb-0547-450a-bda3-4b346dbf0837
2.4GHz Radio Configured:				CHANNEL=6	TX-POWER=8
5GHz   Radio Configured:				CHANNEL=48/20	TX-POWER=14

** Time to run: 6.4 sec
```

Here is what the output will look like if the AP is already assigned to the APoS site:
```
** Setting up APoS AP

APoS-SemFio site already exist.				SITE ID=9ba73ebb-0547-450a-bda3-4b346dbf0837
Survey-2.4 WLAN already exist.				WLAN ID=04adbca0-8e33-416b-bda3-b14c85e22a54
Survey-5 WLAN already exist.				WLAN ID=0431bfdf-e1cc-4df5-9dfc-0bc45e7d62e4
5c5b35cf06df AP has already be claimed to org.		ORG ID=22bfc07a-8591-432e-8825-92593049db0d
Survey-AP AP is already assigned to site.		SITE ID=9ba73ebb-0547-450a-bda3-4b346dbf0837
2.4GHz Radio Configured:				CHANNEL=1	TX-POWER=10
5GHz   Radio Configured:				CHANNEL=157/40	TX-POWER=17

** Time to run: 3.35 sec
```