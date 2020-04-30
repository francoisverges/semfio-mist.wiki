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
     * Tx Power
* Configurations of the 5GHz radio settings:
     * SSID Name
     * Channel
     * Tx Power




Make sure that you set the proper variables in this config.json file before running the script.

***

## Usage
_Note: Before launching the script, make sure that the Access Point you want to configure is connected to the network and has internet connectivity_
![Mist AP](https://www.cleartosend.net/wp-content/uploads/2020/04/mistap.png)

In order to use the script, all you have to do is the following:
`python setup-apos.py config.json`

