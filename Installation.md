The project is composed of different components including Vuejs frontend, Python FatAPI middleware, PostgreSQL + PostGIS database, pg_tileserve for generating and serving vector tiles, and Geoserver for generating raster tiles.

# Cloning the project

The project can be cloned as follows in terminal, locally using git which must be installed locally:

```
https://github.com/MOSIDI-ORG/MOSIDI.git
```

Then, navigate to the innowest root directory:
```
cd MOSIDI
```

# Installing frontend

Installing Node.js and npm is the pre-requisite for installing the frontend. The Node and node package manager (NPM) can be installed using node version manager (NVM) as follows:

```
# installs NVM (Node Version Manager)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
# download and install Node.js
nvm install 20
```
Which installs the node.js version 20. To verify the installation and version of node and npm:

```
# verifies the right Node.js version is in the environment
node -v # should print `v20.12.1`
# verifies the right NPM version is in the environment
npm -v # should print `10.5.0`
```

As the frontend is being developed using Vue.js, the Vue-cli which is a standard tooling for Vue.js development must be installed as follow:

```
npm install -g @vue/cli
```

Which installs vue-cli globally in your machine.

The frontend can be run after installing node, npm and vue-cli. The frontend is included inside the services/frontend directory. To install and run the frontend navigate to the following directory:

```
cd services/frontend
```

Then, install the packages listed in package.json :

```
npm install
```
Finally, the application can be started as follows:
```
npm run serve
```
Which can be accessible in the browser with port 8080:

```
localhost:8080
```

# Installing Python FastAPI

The python version python:3.11 is used in the project which is the pre-requisite for installing and running the backend. 
The FastAPI and Uvicorn can be installed using python package installer (pip) as follow:

```
pip install fastapi
pip install uvicorn
```

To install the required Python packages navigate to the following directory from the root directory:

```
cd services/backend
```

then installed the listed packages inside the requirements.txt file:

```
pip install -r requirements.txt

uvicorn src.main:app --reload --host 0.0.0.0 --port 5000
```

The python backend then will be accessible at the following URL:

```
localhost:5000
```

# Installing PostgreSQL + PostGIS

PostgreSQL installer is available and can be downloaded from the official website:

```
https://www.postgresql.org/download/
``` 
The database dump is included and can be downloaded in ```https://nextcloud.hnee.de/apps/files/files?dir=/Freigaben/04-TV4/05-TV%204%20Projektvorstellung%20(Pitch%20etc.)/Vorversionen/database&fileid=15476751```. To restore the database, a database named 'brandenburg' is created as follow:

```
psql -U postgres -d postgres
```
then

```
CREATE database brandenburg;
```

in which first connects to the default postgres database and from there a new database called brandenburg is created. After the creation of the database, exit the psql shell and restore the downloaded database in the newly generated database using psql utility as follow:

```
psql --username postgres brandenburg < local_path_to_downloaded_database/brandenburg.sql
```

This command will copy all the existing tables with indices and generates postGIS extension as well. To query list of available table names in psql shell, first connect to the database:

```
psql -U postgres -d brandenburg
```
then execute the folloing command:
```
\dt
```

The database contains the following tables:



<img width="536" alt="Screenshot 2024-04-08 at 11 10 30" src="https://github.com/FH-Potsdam/innowest/assets/50631096/a8159eb8-71fa-4dbd-8a55-a1470b6479bc">


# Configure pg_tileserve

pg_tileserve can be downloaded from the official GitHub repository available for Linux, Windows, MacOS, and Docker (https://github.com/CrunchyData/pg_tileserv). After the download, navigate to the root directory of the downloaded file from inside set up the local database URL and run the application. For Windows:

```
SET DATABASE_URL=postgresql://postgres:1234@localhost/brandenburg
```
then 
```
pg_tileserv.exe
```


For MacOS:

```
export DATABASE_URL=postgresql://postgres:1234@localhost/brandenburg
```

then

```
./pg_tileserv

```

The pg_tileserv can be accessible in the browser at the following link:

```
localhost:7800
```
# Installing Geoserver

GeoServer is used to host geodata stored in PostGIS. After installing GeoServer locally, the PostGIS layers must be imported as vector layers within a workspace (e.g., "brandenburg"). 

To do so, import the PostGIS data source. Then publish the following geometries:
* Bundesländer
* Landkreise
* Gemeindeebene
<img width="976" height="303" alt="Screenshot 2026-06-11 at 10 36 24" src="https://github.com/user-attachments/assets/4982a027-92f2-4194-9a4c-0fe2938fe088" />

There is no need to define .sld style for the listed layers.

To request tables and generate vector tiles from GeoServer, the frontend relies on the .env.development file located at the root directory of the frontend (MOSIDI/services/frontend), which can store the following configuration:

 
```
VUE_APP_BASE_URI = "http://127.0.0.1:5000"
VUE_APP_TILE_SERVER_URL = "http://127.0.0.1:7800"
VUE_APP_GEOSERVER_URL = "local_geoserver_url: for instance http://127.0.0.1:8082"
VUE_APP_GEOSERVER_USERNAME = 'geoserver_username'
VUE_APP_GEOSERVER_PASSWORD = 'geoserver_password'


```

# Environmental Variables

The environmental variables are set for saving Geoserver and PostgreSQL credentials and need to be set at the root directory of the application (MOSIDI/). The variable (```.env```) is set at the root of the project directory

```
POSTGRES_USER=postgres_username
POSTGRES_PASSWORD=postgres_password
POSTGRES_DB=brandenburg
POSTGRES_PORT=5432
POSTGRES_HOST=brandenburg_db
GEOSERVER_ADMIN=geoserver_admin
GEOSERVER_PASSWORD=geoserver_password
DEMOGRAPHIC_DATA_FILES_PATH='/app/data/demographic_data'

```

the ```pg_tileserv.env``` is set to save the credentials for tileserver:

```
DATABASE_URL=postgres://postgres_username:postgres_password@brandenburg_db/brandenburg
```
