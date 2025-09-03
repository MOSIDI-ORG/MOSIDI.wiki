# Data Preparation

A new geometry column with point type is created in the kommunales_gebiet table as follows:

```
ALTER TABLE kommunales_gebiet ADD COLUMN centroid GEOMETRY;
```

Then, the generated column is populated using the centroid of each polygon:

```
UPDATE kommunales_gebiet SET centroid = ST_Centroid(geom);
```

The Polygon and the generated centroid column are visualized in the following screenshot:
<p align="center">
<img width="790" alt="Screenshot 2024-02-23 at 11 47 25" src="https://github.com/FH-Potsdam/innowest/assets/50631096/b5dbdb33-38c8-4ce7-a01e-49ab1e532ac5">
</p>

The centroid of the polygon may also be computed by PostGIS ```ST_MaximumInscribedCircle``` and ```ST_PointOnSurface```functions which guarantee that the computed centroid point falls inside the polygon.

However, as we are using pg_tileserv to retrieve the geometries of tables, the centroid column won't be retrieved from a table with a polygon geometry column. To tackle this issue two methods may be examined:
1. Retrieve the centroid from the direct SQL query via API as a GeoJSON file.
2. Generate a separate table with the centroid as the geometry column.
3. Generate Postgres function layer

1. Retrieve the centroid from the direct SQL query via API as a GeoJSON file.
With the first solution, we may avoid generating a new table, but in case of having too many geometry instances the resulting GeoJSON might be great in size and decrease the performance of the app.

2. Generate a separate table with the centroid as the geometry column:

In the second solution enable vector tile server to fetch geometries in a separate table. For generating the new centroid table from the existing kommunales_gebiet table:

```
CREATE TABLE kommunales_gebiet_centroid AS 
SELECT
*
FROM
    kommunales_gebiet
	

ALTER TABLE kommunales_gebiet_centroid ADD COLUMN centroid GEOMETRY(Point, 4326);

UPDATE kommunales_gebiet_centroid SET centroid = ST_Centroid(geom);


ALTER TABLE kommunales_gebiet_centroid DROP COLUMN geom;


ALTER TABLE kommunales_gebiet_centroid RENAME COLUMN centroid to geom;
```
3. Generate Postgres function layer:

With the 3rd method, we define a Postgres function that creates the centroid of the kommunales_gebiet polygon. The benefit of this solution is that the tile service accepts the function layer and can be fetched in the front-end. The function is defined as follows:

```
CREATE OR REPLACE
FUNCTION public.kommunales_gebiet_centroid(
            z integer, x integer, y integer,
            name_prefix text default 'B')
RETURNS bytea
AS $$
    WITH
    bounds AS (
      SELECT ST_TileEnvelope(z, x, y) AS geom
    ),
    mvtgeom AS (
      SELECT ST_AsMVTGeom(ST_Transform(ST_Centroid(t.geom), 3857), bounds.geom) AS geom, t.id as id, t.nationalco as nationalco, t.name as name, t.identifier as identifier, t.inspireid as inspireid, t.national_1 as national_1
      FROM kommunales_gebiet t, bounds
      WHERE ST_Intersects(t.geom, ST_Transform(bounds.geom, 4326))
    
    )
    SELECT ST_AsMVT(mvtgeom, 'default') FROM mvtgeom;
$$
LANGUAGE 'sql'
STABLE
PARALLEL SAFE;
COMMENT ON FUNCTION public.kommunales_gebiet_centroid IS 'computes centroid from kommunales_gebiet table';
```

Then the centroid of the polygon can be fetched in frontend as follows:

```
http://localhost:7800/public.kommunales_gebiet_centroid_point/{z}/{x}/{y}.pbf
```

The problem with the 3rd method is that the function will be executed with every tile request in front-end (zoom in, zoom out, pan). This might be computationally expensive and hardware demanding.

