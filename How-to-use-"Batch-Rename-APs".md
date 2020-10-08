## Caution / Warning
Executing this script might disconnect any client devices currently connected to the AP you rename!
Please make sure that no clients are connected to the APs before executing this script against your infrastructure.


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

Here is an example:
``` json
{
  "api": {
    "org_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "token": "ApUYc...hsO",
    "mist_url": "https://api.mist.com/api/v1/"
  },

  "site": {
    "name": "APoS-SemFio"
  }
}
```

Make sure that you set the proper variables in this config.json file before running the script.


## Input File
You will have to feed the script with a CSV file containing the MAC address of all the Mist APs you want to rename as well as their new corresponding name. It is important that this CSV file follows this format:
``` csv
name,mac
SemFio-AP01, aabbcc001122
SemFio-AP02, aabbcc001123
SemFio-AP03, aabbcc001124
SemFio-AP04, aabbcc001125
SemFio-AP05, aabbcc001126
SemFio-AP06, aabbcc001127
SemFio-AP07, aabbcc001128
SemFio-AP08, aabbcc001129
SemFio-AP09, aabbcc00112a
SemFio-AP10, aabbcc00112b
```


## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-mist.git`

Then you can navigate to the script directory:
`cd semfio-mist/Batch-Rename-APs`




## Usage
In order to use the script, all you have to do is the following:

```python batch-rename-aps.py config.json aps-names.csv```

Here is what the output will look like if the AP is brand new out of the box:
```
** Setting up APoS AP

** Batch renaming APs...

aabbcc001122 renamed from SemFio-AP-01 to SemFio-AP01
aabbcc001123 renamed from SemFio-AP-02 to SemFio-AP02
aabbcc001124 renamed from SemFio-AP-03 to SemFio-AP03
aabbcc001125 renamed from SemFio-AP-04 to SemFio-AP04
aabbcc001126 renamed from SemFio-AP-05 to SemFio-AP05
aabbcc001127 renamed from SemFio-AP-06 to SemFio-AP06
aabbcc001128 renamed from SemFio-AP-07 to SemFio-AP07
aabbcc001129 renamed from SemFio-AP-08 to SemFio-AP08
aabbcc00112a renamed from SemFio-AP-09 to SemFio-AP09
aabbcc00112b renamed from SemFio-AP-10 to SemFio-AP10

** Time to run: 3.24 sec
```

