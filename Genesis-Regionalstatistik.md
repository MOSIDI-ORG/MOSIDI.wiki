# General information
There are two API's that use the same underlying system (let's call it the Genesis system), but have different datasets and urls.
1. Regionalstatistik (states) [https://www.regionalstatistik.de/genesisws/rest/2020/](https://www.regionalstatistik.de/genesisws/rest/2020/)
2. Genesis (federal) [https://www-genesis.destatis.de/genesisWS/rest/2020](https://www-genesis.destatis.de/genesisWS/rest/2020)

Both API's can be used without creating an account, but in this case some functionality is hidden. Also, both API's are different systems, meaning that created accounts are **not** shared and each API would require a separate account.


# Intro
External guide: [API Guide - Genesis (federal) [german]](https://www.regionalstatistik.de/genesis/online?Menu=Webservice#abreadcrumb)

The following focuses on the Genesis system in general and everything can be applied to both webservices.
Genesis has different types of data like tables, time series, statistics, etc. The rawest form of data are the so called cubes. These data structures contain a lot of metadata and cannot be handled like normal csv files. 

**Note:** Tables also have a varying structure (placing of time on x/y axis), but there is no metadata to see this beforehand, which makes automatic parsing more annoying. Therefore cubes are prioritized over tables.


# Finding data
Most data can be looked up in both web services, with the only exception being the cubes. However each cube has a corresponding table (with a similar code).
1. Search for a keyword you want to collect data on in one of the API's
2. Copy the name of table you want to use and paste it into the python script below

```python
import json
import os
from dotenv import load_dotenv
import requests

# load user credentials over .env file; format is key=value
# expects .env in the same directory as this script
load_dotenv() 

#username = os.getenv('genesis_user')
#password = os.getenv('genesis_pw')
username = os.getenv('regionalstatistik_username')
password = os.getenv('regionalstatistik_password')

#url = "https://www-genesis.destatis.de/genesisWS/rest/2020"
url = "https://www.regionalstatistik.de/genesisws/rest/2020"

params = dict(
        username=username, # credentials are optional, should work without an account
        password=password,
        language="de",
        term="keyword", # replace string with your keyword
        category="cubes",
        pagelength=500
    )

response = requests.get(url + "/find/find", params=params)
print(response.url)

if response.status_code == requests.codes.ok:    
    if(json.loads(response.content)):
        print("Retrieving results ... ")
        with open('reponse.json', 'w', encoding='utf8') as json_file:
            json.dump(json.loads(response.content), json_file, indent=4, ensure_ascii=False)
    else:
        print("No data have been found!")
else:
    print(response.content)
```

3. The response to this call should now list a ton of similarly named cubes with different combinations of classifiers. If you want the data at the municipality level, look for the 'Gemeinde' abbreviation: 'GJ'. 
4. Copy and paste the code of the cube you want into the genesis_import.py script.