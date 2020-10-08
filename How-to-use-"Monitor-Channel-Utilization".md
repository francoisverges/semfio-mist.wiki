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


## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-mist.git`

Then you can navigate to the script directory:
`cd semfio-mist/monitor_channel_utilization`


## Usage
In order to use the script, all you have to do is the following:

```python monitor_channel_utilization.py```

Here is an example of the output will be able to see:
```
** MONITORING CHANNEL UTILIZATION...

+--------------+---------+-----------+----------+---------+---------+--------+
|   AP Name    | 2.4 Ch. | 2.4 Util. | 2.4 Clts |  5 Ch.  | 5 Util. | 5 Clts |
+--------------+---------+-----------+----------+---------+---------+--------+
| SemFio-AP-02 |    1    |    20%    |    0     | 140(40) |    2%   |   0    |
| SemFio-AP-04 |    11   |    29%    |    0     |  52(40) |    1%   |   0    |
+--------------+---------+-----------+----------+---------+---------+--------+

** Time to run: 0.88 sec
```

The script will sort the AP by the 5GHz channel utilization placing the higher utilized channels at the top of the table.