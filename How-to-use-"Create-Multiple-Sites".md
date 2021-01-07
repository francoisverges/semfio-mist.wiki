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

## Input File
You will have to feed the script with a CSV file containing the details on the sites you want to create in your Mist organization. This file will include the following pieces of information:
* Site Name
* Site Group
* Site Address
* RF Template Name

It is important that this CSV file follows this format:
``` csv
site_name,site_group,site_address,rf_template
"Stade de France",Ligue_1,"93200 Saint-Denis, France", Stadium_FR
"Rogers Centre",MLS,"1 Blue Jays Way, Toronto, ON M5V 1J1", Stadium_CA
Maracana,CBF,"Av. Pres. Castelo Branco, Portão 3 - Maracanã, Rio de Janeiro - RJ, 20271-130, Brazil", Stadium_BR
"Groupama Stadium",Ligue_1,"10 Avenue Simone Veil, 69150 Décines-Charpieu, France", Stadium_FR
Velodrome,Ligue_1,"3 Boulevard Michelet, 13008 Marseille, France", Stadium_FR
"Stade Pierre Mauroy",Ligue_1,"261 Boulevard de Tournai, 59650 Villeneuve-d'Ascq, France", Stadium_FR
"Emirates Stadium",Premier_League,"Hornsey Rd, London N7 7AJ, United Kingdom",Stadium_UK
"Stamford Bridge",Premier_League,"Fulham Rd, Fulham, London SW6 1HS, United Kingdom",Stadium_UK
"Old Trafford",Premier_League,"Sir Matt Busby Way, Old Trafford, Stretford, Manchester M16 0RA, United Kingdom",Stadium_UK
Anfield,Premier_League,"Anfield Rd, Anfield, Liverpool L4 0TH, United Kingdom",Stadium_UK
"Camp Nou",Liga,"C. d'Arístides Maillol, 12, 08028 Barcelona, Spain",Stadium_SP
"Santiago Bernabeu",Liga,"Av. de Concha Espina, 1, 28036 Madrid, Spain",Stadium_SP
"Allianz Arena",Bundesliga,"Werner-Heisenberg-Allee 25, 80939 München, Germany",Stadium_GE
"Signal Iduna Park",Bundesliga,"Strobelallee 50, 44139 Dortmund, Germany",Stadium_GE
"Allianz Juventus Stadium",Serie_A,"Corso Gaetano Scirea, 50, 10151 Torino TO, Italy",Stadium_IT
"San Siro",Serie_A,"Via Piccolomini, 5, 20151 Milan Italy",Stadium_IT
"Luzhniki Stadium",Russian_Premier_League,"ul. Luzhniki, 24, Moscow, Russia, 119048",Stadium_RU
"Stadio Olimpico",Serie_A,"Viale dei Gladiatori, 00135 Rome, Italy",Stadium_IT
Olympiastadion,Bundesliga,"Olympischer Platz 3, 14053 Berlin, Germany",Stadium_GE
"Metropolitano Stadium",Liga,"Av. Luis Aragones, 4, 28022 Madrid, Spain",Stadium_SP
"Estádio da Luz",Primeira_Liga,"Av. Eusébio da Silva Ferreira, 1500-313 Lisboa, Portugal",Stadium_PT
"Estádio do Dragão",Primeira_Liga,"Via Futebol Clube do Porto, 4350-415 Porto, Portugal",Stadium_PT
"Matmut Atlantique",Ligue_1,"Cours Jules-Ladoumègue, 33300 Bordeaux, Gironde, France",Stadium_FR
"Stade Gaston Gérard",Ligue_1,"Place Gaston Gérard, 21000 Dijon, France",Stadium_FR
"Stade Louis II",Ligue_1,"7 Avenue des Castelans, 98000 Monaco",Stadium_FR
```

## Download From macOS Terminal
Here is how to install the script to use it on your own machine:
`git clone https://github.com/francoisverges/semfio-mist.git`

Then you can navigate to the script directory:
`cd semfio-mist/Create-Mulitple-Sites`


## Usage
