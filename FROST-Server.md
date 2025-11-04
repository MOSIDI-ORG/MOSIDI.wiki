## Sending data to the FROST server

Before sending data to the FROST server, make sure the required entities for your *observations* exist in the system. (See also the official [documentation](https://fraunhoferiosb.github.io/FROST-Server/sensorthingsapi/deploy/1_CreatingEntities.html) on this).

Use authentication for the calls below!

Update properties for the example calls and make sure the `"@iot.id":` 999 is set.

Using GET request, gets you a list of existing entities, with POST new entities are created.

1. The Think is usuall already created. Get the ID of the **Thing**: https://tv4-geo-dev.innowest-brandenburg.de/FROST-Server/v1.1/Things
2. Create a location for your sensor: https://tv4-geo-dev.innowest-brandenburg.de/FROST-Server/v1.1/Locations
```json
{
	"name": "Location of my kitchen",
	"description": "This is where my kitchen is",
	"properties": {},
	"encodingType": "application/geo+json",
	"location": {
		"type": "Point",
		"coordinates": [
			8.10,
			50.00
		]
	},
	"Things": [
		{
			"@iot.id": 999
		}
	]
}
```
3. Create an **ObservedProperty**: https://tv4-geo-dev.innowest-brandenburg.de/FROST-Server/v1.1/ObservedProperties
```json
{
  "name": "Temperature",
  "description": "Temperature",
  "properties": {},
  "definition": "http://dd.eionet.europa.eu/vocabularyconcept/aq/meteoparameter/54"
}
```
4. Create a **Sensor**: https://tv4-geo-dev.innowest-brandenburg.de/FROST-Server/v1.1/Sensors
```json
{
  "name": "HDT22",
  "description": "A cheap sensor that measures Temperature and Humidity",
  "properties": {},
  "encodingType": "application/pdf",
  "metadata": "https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf"
}

```
5. Create a **Datastream**: https://tv4-geo-dev.innowest-brandenburg.de/FROST-Server/v1.1/Datastreams
```json
{
  "name" : "Temperature in the Kitchen",
  "description" : "The temperature in the kitchen, measured by the sensor next to the window",
  "observationType": "http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement",
  "unitOfMeasurement": {
    "name": "Degree Celsius",
    "symbol": "°C",
    "definition": "ucum:Cel"
  },
  "Thing": {"@iot.id": 999},
  "Sensor": {"@iot.id": 999},
  "ObservedProperty": {"@iot.id": 999}
}
```
6. Finally we can send the actual observations: https://tv4-geo-dev.innowest-brandenburg.de/FROST-Server/v1.1/Observations
```json
{
  "result" : 21,
  "Datastream": {"@iot.id": 999}
}
```

If you are sending your data from TTN, use this middleware to forward your data to the frost server, as TTN is incompatible with FROST (as far as we have figured out). We are hosting this simple script on DENO: https://github.com/FH-Potsdam/ttn-to-frost-forwarder/