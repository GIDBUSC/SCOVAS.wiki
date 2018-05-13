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
/*Analyze the number the extreme hot days in Colubmia, SC area from 1980 to 2015.*/
CREATE VIEW dailymean AS
SELECT year,month,day,Avg_T(grid) AS grid  
FROM MST1NXMLD  
WHERE variable='TSURF' AND year BETWEEN 1980 AND 2015 
AOI = REGION.BBOX(33.945,34.059,-81.107,-80.970) /*Columbia, SC area*/
GROUP BY year, month, day;

SELECT year,month,
Sum(IF(Max_S(grid)>305.37,1,0)) AS extreme_days_x1,
Render(Sum_T(GreaterThanCons(grid,305.37))) AS extreme_days_each_cell
FROM dailymean   
GROUP BY year,month ORDER BY year,month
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