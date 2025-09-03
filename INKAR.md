# Data source
The INKAR dataset was downloaded from its official website: https://www.bbr-server.de/imagemap/inkar/download/inkar_2022.zip. The zipped file includes four files as follows:
* ?bersicht der Indikatoren.xlsx
* Referenz Gemeinden, Kreise, NUTS.xlsx
* inkar_2022.csv
* Readme.txt

In which the **inkar_2022.csv** includes the indicators covering the whole of Germany for the varieties of the political boundary units, and **?bersicht der Indikatoren.xlsx** includes the metadata. As can be seen from the file name, there is a question mark at the beginning of the file name which may cause an error in the unzipping stage of the automated data extraction process.

# Data pre-processing

## Indicator dataset

As mentioned, the **inkar_2022.csv** contains indicator information covering the whole of Germany. In this stage, we manipulate the dataset and limit the indicators that cover our study area and statistical units. This process is done using Python and then is followd by SQL for further data manipulation and import of the final dataset in the database table.

### Python
The Python code for data preprocessing was written in Jupyter Notebook with Python 3.
First, the .csv dataset is loaded and the panda's data frame is created:

```
import pandas as pd
inkar_df = pd.read_csv("local_absolute_path_of_the_dataset/inkar_2022.csv",on_bad_lines='skip' , sep=';')
```

As shown in the following screenshot, The dataset includes 25323758 rows with 8 columns including Bereich, ID, Indikator, Raumbezug, Kennziffer, Name, Zeitbezug and Wert.

<p align="center">
<img width="1090"  alt="Screenshot 2024-02-22 at 15 31 53" src="https://github.com/FH-Potsdam/innowest/assets/50631096/e93cbc1c-6036-49b8-b563-c9dbe2ff7ab1">
</p>

As can be seen, the decimal part of the float numbers in the Wert column is separated by a comma. As the column is used as a number, the comma is replaced with the point as the separator:

```
inkar_df['Wert'].replace(',', '.', regex=True)
```

Further, the data frame is filtered if they include inside the study area. The targetted granularity of the study area is at the 'Gemeinden' level. The national codes of the 'Gemeinden' in the study area were retrieved from the geographical dataset and is used to filter the dataset.

```
nationalcodes= [12068417,12073430,12063274,12072169,12070296,12069020,12072014,12070153,12068372,12068324,12060250,12072157,12068437,12063273,12069232,12073579,12073572,12063088,12060296,12069604,12063080,12060024,12072297,12063252,12069397,12068117,12072017,12069306,12069216,12070280,12070266,12060149,12063240,12070300,12068425,12068452,12063142,12060128,12069224,12073069,12070325,12063357,12063094,12065096,12063186,12069680,12070302,12069616,12069056,12068181,12073093,12060269,12060280,12060172,12069632,12072312,12068109,12073565,12068188,12060198,12060181,12063134,12063036,12073085,12060045,12068320,12073189,12065036,12069474,12060034,12070173,12063189,12073008,12060154,12069345,12073569,12070008,12073520,12065301,12073404,12068353,12065084,12069304,12073201,12063228,12063260,12069596,12072477,12063056,12069028,12068264,12065198,12070125,12069648,12068409,12070096,12065136,12065310,12065251,12069249,12069448,12065165,12073157,12060100,12065193,12073578,12063202,12065276,12065117,12070244,12063161,12063244,12070416,12068413,12073458,12060192,12072053,12063165,12063112,12063212,12073097,12060176,12063256,12068468,12068072,12060020,12073532,12060068,12070222,12069541,12069270,12063208,12060161,12070246,12072055,12070316,12069052,12060036,12065332,12060012,12069018,12072298,12060005,12072120,12073261,12072002,12069017,12073309,12073452,12069076,12065256,12070241,12073429,12072240,12073393,12070145,12060092,12069454,12065144,12069485,12068306,12073645,12068477,12068426,12069402,12069089,12069665,12069019,12051000,12072232,12065180,12070348,12070060,12073384,12065225,12065100,12069656,12069696,12073225,12069590,12070149,12065356,12069470,12063293,12072340,12060052,12069688,12069537,12073216,12063148,12073440,12070393,12073490,12068501,12068280,12068052,12070052,12054000,12070424,12069460,12060185,12070236,12073396,12070028,12072426]



filtered_df = inkar_df[inkar_df['Kennziffer'].isin(nationalcodes)]
```

Finally, the filtered data frame is saved in .csv format as follows:

```
filtered_df.to_csv('/local_path/inkar_bb.csv', index = False, encoding='utf-8') 
```

### SQL

In this part, the preprocessed dataset in .csv format is stored in the database as a table. For this end, an empty table named 'dashboard_data' with column names and types corresponding to the column name in the .csv file is created as follows:

```
CREATE TABLE dashboard_data (bereich VARCHAR(200), ID int, indikator VARCHAR(200), raumbezug VARCHAR(200), kennziffer integer, name VARCHAR(200), zeitbezug int, wert VARCHAR);
```

Next, the .CSV file is copied into the generated table as follows:

```
COPY dashboard_data (bereich, ID, indikator, raumbezug, kennziffer, name, zeitbezug, were) 
FROM '/local_path/inkar_bb.csv' DELIMITER ',' CSV HEADER;
```

Next, all the table rows whose spatial reference is not equal to 'Gemeinden' will be eliminated:


```
DELETE FROM dashboard_data WHERE raumbezug != 'Gemeinden';

```

Further, The id column is set as primary key of the table, and 'wert' column is transformed to numeric value as follow:

```
ALTER TABLE dashboard_data DROP COLUMN id;

ALTER TABLE dashboard_data ADD COLUMN id serial primary key;

UPDATE dashboard_data SET wert = replace(wert,',','.')::numeric ;

UPDATE dashboard_data SET wert = cast(wert as double precision);
```

Next, a new column named 'zeit_wert_array' in JSON format is generated which contains time, value, and spatial reference of each table record:

```
ALTER TABLE dashboard_data
ADD COLUMN zeit_wert_array jsonb;

```
Finally, the newly generated column is populated as follows:

```
CREATE TEMPORARY TABLE temp_aggregated_data AS
SELECT
    indikator,
    kennziffer,
    json_agg(
        json_build_object(
            'kennziffer', kennziffer,
            'zeitbezug', zeitbezug,
            'wert', wert::float,
            'class',
            CASE
                WHEN wert::float >= min_wert::float AND wert::float < class1::float THEN 'Class 1'
                WHEN wert::float >= class1::float AND wert::float < class2::float THEN 'Class 2'
                WHEN wert::float >= class2::float AND wert::float < class3::float THEN 'Class 3'
                WHEN wert::float >= class3::float AND wert::float < class4::float THEN 'Class 4'
                ELSE 'Class 5'
            END
        ) ORDER BY zeitbezug
    ) as zeit_wert_array
FROM (
    SELECT
        indikator,
        kennziffer,
        zeitbezug,
        wert,
        ntile(5) OVER (PARTITION BY indikator ORDER BY wert) as class,
        min(wert::float) OVER (PARTITION BY indikator) as min_wert,
        max(wert::float) OVER (PARTITION BY indikator) as max_wert,
        (max(wert::float) OVER (PARTITION BY indikator) - min(wert::float) OVER (PARTITION BY indikator)) / 5 as class_interval,
        (min(wert::float) OVER (PARTITION BY indikator) + (max(wert::float) OVER (PARTITION BY indikator) - min(wert::float) OVER (PARTITION BY indikator)) / 5)::text as class1,
        (min(wert::float) OVER (PARTITION BY indikator) + (max(wert::float) OVER (PARTITION BY indikator) - min(wert::float) OVER (PARTITION BY indikator)) / 5 * 2)::text as class2,
        (min(wert::float) OVER (PARTITION BY indikator) + (max(wert::float) OVER (PARTITION BY indikator) - min(wert::float) OVER (PARTITION BY indikator)) / 5 * 3)::text as class3,
        (min(wert::float) OVER (PARTITION BY indikator) + (max(wert::float) OVER (PARTITION BY indikator) - min(wert::float) OVER (PARTITION BY indikator)) / 5 * 4)::text as class4
    FROM dashboard_data
) subquery
GROUP BY indikator, kennziffer;

TRUNCATE dashboard_data;

INSERT INTO dashboard_data (indikator, kennziffer, zeit_wert_array)
SELECT indikator, kennziffer, zeit_wert_array
FROM temp_aggregated_data;

DROP TABLE temp_aggregated_data;
```


## Metadata dataset

### Python

The metadata information for the filtered indicator records is contained inside the '?bersicht der Indikatoren.xlsx' file. The Panda dataframe is created from the .xlsx file as follows:

```
metadata = pd.read_excel("/path_to_metadata_dir/bersicht_der_Indikatoren.xlsx", sheet_name='ZOM')

```
<img width="1084" alt="Screenshot 2024-03-15 at 12 09 52" src="https://github.com/FH-Potsdam/innowest/assets/50631096/e8b92648-54f1-4f2c-82f6-d6261cbd1f85">

As it is shown, indices number 1 and 2 don't contain any information and will be eliminated from dataset:

```
newdf = metadata.drop(metadata.index[[1, 2]])
```

The actual column names are included in the first row. The new columns are set as below:

```
newdf.columns = newdf.iloc[0]
newdf = newdf[1:]
```

The 'M_ID' and 'id' columns are duplicated. Therefore, the 'M_ID' column is dropped:

```
newdf.drop(['M_ID'], axis = 1, inplace = True)
```

Next, the column names are renamed and transformed to lowercase:

```
newdf.rename(columns={
                   'ID': 'id',
                   'Kurzname': 'kurzname',
                   'Name':'name',
                   'Algorithmus': 'algorithmus',
                   'Anmerkungen': 'anmerkungen',
                   'Statistische Grundlagen': 'statistische_grundlagen',
                   'Gemeinde': 'gemeinde',
                   'Zeitreihe / Jahr / Entwicklung': 'zeitreihe_jahr_entwicklung',
                   'Kartierbar':'kartierbar'
                   },
          inplace=True, errors='raise')
```

Further, the rows whose id value is null are eliminated from the dataset:

```
newdf = newdf[newdf['id'].notna()]
```

Finally, the dataset is saved as the CSV file:

```
newdf.to_csv('/local_path/inkar_bb_metadata.csv', index = False, encoding='utf-8') 

```

### SQL

Similar to the indicator dataset, a table named 'dashboard_data_metadata' is created in the database as follows:

```
CREATE TABLE dashboard_data_metadata (id int, kurzname text, name text, algorithmus text, anmerkungen text, statistische_grundlagen text, gemeinde text, zeitreihe_jahr_entwicklung text, kartierbar text);
```

Next, the metadata .CSV file is copied into the generated table as follows:

```
COPY dashboard_data_metadata (id, kurzname, name, algorithmus, anmerkungen, statistische_grundlagen, gemeinde, zeitreihe_jahr_entwicklung, kartierbar) 
FROM '/local_path/inkar_bb_metadata.csv' DELIMITER ',' CSV HEADER;
```