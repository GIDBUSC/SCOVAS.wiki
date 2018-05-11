#### You can use both UDSFs and Esri Hive Spatial functions(UDF) in SCOVAS seamlessly
Following example shows the zonal statistics of NASA MERRA data using the world countries as the zone input. 
* Example: http://gis.cas.sc.edu/scovas?id=1513521546674
```sql
drop view if exists gridpoint;
create view gridpoint as 
select GridToPoints(avg_t(grid)) from MST1NXMLD where 
variable = "TSURF" and year = 2015;

select a.fips_cntry, avg(b.value) as mean from countries a
JOIN gridpoint b
where ST_contains(a.boundaryshape,ST_Point(b.longitude,b.latitude))
group by a.fips_cntry
VISUALIZE AS vis.ChoroplethMap
```
More information about Esri Hive Spaital UDFs can be found at: https://github.com/Esri/spatial-framework-for-hadoop/wiki/Hive-Spatial