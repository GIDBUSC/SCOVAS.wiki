## Logical Operations between a grid and a primitive value
Returns a new grid with each cell value equals to the boolean result(1 for true, 0 for false) of the logical comparison.
### GreaterThanCons
* Syntax: `GreaterThanCons(grid,floatValue)`
### GreaterEqualThanCons
* Syntax: `GreaterEqualThanCons(grid,floatValue)`
### LessThanCons
* Syntax: `LessThanCons(grid,floatValue)`
### LessEqualThanCons
* Syntax: `LessEqualThanCons(grid,floatValue)`
### EqualToCons
* Syntax: `EqualToCons(grid,floatValue)`
* Example: functions used `GreaterThanCons, Max_S, Sum_T, Sum, IF`
```sql
/*Calculate the number of extreme heat days for each grid cell of each year for the world from 1980 to 2015.*/
drop view if exists daily;
create view Daily as
select year,month,day,
GreaterEqualThanCons(Sum_T(GreaterThanCons(grid,308.15)),1) as isExtreme from MST1NXMLD  
where variable='TSURF' and year between 1980 and 2015 and AOI = REGION.World
group by year,month,day;

select year,Avg_S(Sum_T(isExtreme)) as global_heat_days_x, Render(Sum_T(isExtreme)) as extreme_map
from Daily group by year order by year asc
visualize as vis.TimeSeries,vis.Animation
```

## Logical Operations for two grids
Returns a new grid with each cell value equals to the boolean result(1 for true, 0 for false) of the logical comparison.
### GreaterThan
* Syntax: `GreaterThan(grid1,grid2)`
### GreaterEqualThan
* Syntax: `GreaterEqualThan(grid1,grid2)`
### LessThanCons
* Syntax: `LessThan(grid1,grid2)`
### LessEqualThan
* Syntax: `LessEqualThan(grid1,grid2)`
### EqualTo
* Syntax: `EqualTo(grid1,grid2)`