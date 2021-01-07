## Caution / Warning
Use this script at your own risk. Make sure you understand what you are doing before executing it.

## Prerequisites
This script require you to have the following modules installed in your Python environment:
* requests
* semfio-mist
* geocoder

If the modules are not installed, run the following command to install it: `pip install requests semfio-mist`

You will also need to register and get a Google API key to be able to use the Google Geocoder API. Follow the following instructions to retrieve your Google API key: [Get Google API Key](https://developers.google.com/maps/documentation/javascript/get-api-key?utm_source=google&utm_medium=cpc&utm_campaign=FY20-Q3-global-demandgen-displayonnetworkhouseads-cs-GMP_maps_contactsal_saf_v2&utm_content=text-ad-none-none-DEV_c-CRE_315916118159-ADGP_Hybrid+%7C+AW+SEM+%7C+SKWS+~+Geocoding+API-KWID_43700039136946657-kwd-335278985932-userloc_9000807&utm_term=KW_%2Bgeocoder%20%2Bapi-ST_%2Bgeocoder+%2Bapi&gclid=CjwKCAiA_9r_BRBZEiwAHZ_v13iYC_7m9xeeQSk5IZKFIpVRou-vvkJAZnXVu2KzKRRDE8VVDqF9NRoCdkMQAvD_BwE)

## Configurations
The `config.json` file is used to configure the following settings:
* Your Mist Organization information:
     * Organization ID
     * Your Mist API Token
* Your Google API information
     * Your Google API key

Here is an example:
``` json
{
  "org_id": "<org_id>",
  "token": "<token>",
  "google_api_key": "<google_api_key>"
}
```

Feel free to modify the `config-example.json` file and rename it to `config.json` and place it in the same directory as the script file.
Make sure that you set the proper variables in this config.json file before running the script.


## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-mist.git`

Then you can navigate to the script directory:
`cd semfio-mist/Create-Mulitple-Sites`


## Usage