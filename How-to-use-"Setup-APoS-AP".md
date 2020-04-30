## Configurations
The `config.json` file is used to configure the following settings:
* Your Mist API settings:
     * Organization ID 
     * Token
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

***

## Usage
_Note: Before launching the script, make sure that the Access Point you want to configure is connected to the network and has internet connectivity_
![Mist AP](https://www.cleartosend.net/wp-content/uploads/2020/04/mistap.jpg)

In order to use the script, all you have to do is the following:

```python setup-apos.py config.json```

