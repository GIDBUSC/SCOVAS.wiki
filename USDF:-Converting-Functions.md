Convert the data from one format(e.g., grid) to another format(e.g., image)

### GridToPoints
* Syntax: `GridToPoints(grid)` returns a table with each row containing the latitude, longitude, and value of a grid cell. (data points) 
* Example:
```sql
select GridToPoints(Avg_T(grid))
 	from MST1NXMLD 
 	where variable='TSURF' and year = 2000 and month =7
	and AOI = REGION.BboxOnMap
 VISUALIZE AS Point
```
* Example 2:
```sql
/*Zonal statistics: Meteorological measurements (daily precipitation) using US state
boundary as zone input*/
SELECT a.state_name, AVG(b.value) AS mean FROM States a
JOIN ghcn_daily b
WHERE b.year = 2015 AND b.variable = "PRCP" 
AND ST_contains(a.boundaryshape,ST_Point(b.longitude,b.latitude))
GROUP BY a.state_name
VISUALIZE AS vis.ChoroplethMap
```
Try it yourself: http://gis.cas.sc.edu/scovas/?id=1521379439700
### Render
* Syntax: `Render(grid)` generates an image map for the for each passed grid. 
* Example:
```sql
select year,month,day,avg(Avg_S(grid)) as mean_x, Render(Avg_T(grid)) as image 
 	from MST1NXMLD 
 	where variable='TSURF' and year between 2013 and 2015 
 	group by year,month,day 
 	order by year,month,day asc
 VISUALIZE AS vis.TimeSeries,vis.Map,vis.Animation,vis.TemporalHeatmap,vis.TimeSeriesBrush	
```
Try it yourself: http://gis.cas.sc.edu/scovas/?id=1489552188217