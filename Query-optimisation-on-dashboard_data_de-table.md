# Current table schema and indices

The current table schema and defined indices for the dashboard_data_de table are as follows:

<img width="1202" alt="Screenshot 2024-09-09 at 09 14 28" src="https://github.com/user-attachments/assets/0c88f99f-0c9c-4968-89f7-f53d5eeeb381">

The front end sends an indicator name as the payload to the Python back-end and it executes the following parametrized SQL query against the dashboard_data_de table to retrieve the whole zeit_wert_array column which is a JSON column without index.

```
select zeit_wert_array from dashboard_data_de where indikator = '%s'; """ % (indicator,)
```

The “Allgemeinbildende Schulen” indicator with two available years was selected for the test. The whole pipeline including sending payload, executing SQL query, and sending back to JSON column to the frontend on MacBook pro-M2 takes 376ms of which 366ms was dedicated for the server response including SQL query and response. The length of the content is 1191184 or ≈ 1.19MB and 11.000 records were retrieved.

![Picture1](https://github.com/user-attachments/assets/0160fc5a-4f37-4fdc-842d-d4371c4a47d4)

# Creating index on "zeit_wert_array" and "indikator" columns for the existing table

We use GIN and BTREE to create indices on "zeit_wert_array" and "indikator" columns accordingly:

```
CREATE INDEX idx_zeit_wert_array_gin ON dashboard_data_de USING GIN (zeit_wert_array);
```

```
CREATE INDEX idx_indikator ON dashboard_data_de USING BTREE (indikator);
```

The new table definition with indices is as follows:

<img width="1178" alt="Screenshot 2024-09-09 at 09 20 04" src="https://github.com/user-attachments/assets/66b691ff-9251-4449-a366-e7648a7e7094">


The results for similar indicators with the defined indices are as follows:
![Picture2](https://github.com/user-attachments/assets/3028857d-ba6d-4652-b030-5daf0f081cf3)



On the same device, the process takes **260ms** which **256ms** was dedicated for the server response including SQL query and response which means a **30% improvement in query performance**.

# New table schema with splitting down the jsonb column

A new table named dashboard_data_de_expanded  was created and the jsonb column including zeit, kennzifer and wert from dashboard_data_de was split into columns as follows:


```
CREATE TABLE dashboard_data_de_expanded (
    id SERIAL PRIMARY KEY,
    indikator TEXT,        
    kennziffer TEXT,
    wert NUMERIC,
    zeitbezug INT
);
         
         
INSERT INTO dashboard_data_de_expanded (indikator, kennziffer, wert, zeitbezug)
SELECT 
    indikator,
    (jsonb_array_element ->> 'kennziffer') AS kennziffer,
    (jsonb_array_element ->> 'wert')::numeric AS wert,
    (jsonb_array_element ->> 'zeitbezug')::int AS zeitbezug
FROM 
    dashboard_data_de, 
    jsonb_array_elements(zeit_wert_array) AS jsonb_array_element;

```

Three indices were created on indikator, kennziffer, and wert columns:



```
CREATE INDEX idx_indikator_expanded ON dashboard_data_de_expanded USING BTREE (indikator);
```

```
CREATE INDEX idx_kennziffer_expanded ON dashboard_data_de_expanded USING BTREE (kennziffer);
```

```
CREATE INDEX idx_wert_expanded ON dashboard_data_de_expanded USING BTREE (wert);
```
The new table specifications are as follows:

<img width="1099" alt="Screenshot 2024-09-09 at 09 25 25" src="https://github.com/user-attachments/assets/a74075be-ad4b-4bdc-84c1-789f91aebcd7">

The SQL query on the backend was changed as follow:

```
SELECT kennziffer, wert, zeitbezug FROM dashboard_data_de_expanded WHERE indikator = '%s'; """ % (indicator,)
```

which retrieves kennziffer, wert, zeitbezug columns. This query increases the retrieved records multiplied by available years for the selected indicators. 

![Picture3](https://github.com/user-attachments/assets/73a0580f-5eef-43f4-bed0-4d9cd6d99ca4)

The same query for the selected indicator in the front end retrieving all the available years takes 175ms with the content length of 443116 bytes or 450 KB.
 
The SQL query performance in the new table format has been enhanced by 30% for the “Allgemeinbildende Schulen” with two available years.
 
 
Querying the “Arbeitslosigkeit” indicator with 4 available years the first table format with JSON column takes **323ms** in comparison with the new table format which takes 245ms with 25% performance increase.



