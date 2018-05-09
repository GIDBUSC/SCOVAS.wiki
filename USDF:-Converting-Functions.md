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

### Render
* Syntax: `Render(grid)` generates an image map for the for each passed grid. 
* Example:
```sql
select year,month,day,avg(Avg_S(grid)) as mean_x, Render(Avg_T(grid)) as image 
 	from MST1NXMLD 
 	where variable='TSURF' and year between 2013 and 2015 
 	group by year,month,day 
 	order by year,month,day asc
 VISUALIZE AS vis.Animation,vis.TemporalHeatmap,vis.TimeSeriesBrush		
```