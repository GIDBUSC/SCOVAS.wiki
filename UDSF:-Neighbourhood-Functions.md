Neighbourhood Functions are used for supporting spatial neighbourhood analysis. It uses a moving window to define the neighbourhood for each cell in the grid, and all cells contained in the neighbourhood are summarized using the statistical function to obtain a statistic. This statistic is then assigned to the cell. Local transformation produces a new grid with each cell summarizing its neighbouring cells. Neighbourhood Functions coupled with temporal transformation provides a powerful method to explore the spatiotemporal dynamics of climate phenomena. 
### RoveWindow
* Syntax: `RoveWindow(grid,windowSize,statType)` returns a new grid. `windowSize `indicate the number of neighbor cells, .e.g. if windowSize=1, then it will be a 3 * 3 window.
   
   Currently supported statistic types(`statType`): 
    * avg
    * sum
    * std
    * median
* Example:
```sql
/*Explore the hourly local variability of the July land surface temperature by aggregating the MERRA landdata from 2001 to 2010. */
SELECT   hour, Render(RoveWindow(Avg_T(grid),"3","std")) FROM MST1NXMLD 
WHERE    variable="TSURF" 
AND      year BETWEEN 2001 AND 2010 
AND      month=7  GROUP BY hour
```
### RoveWindowBivariate
* Syntax: `RoveWindowBivariate(grid1,grid2,windowSize,statType)` returns a new grid. `windowSize `indicate the number of neighbor cells, .e.g. if windowSize=1, then it will be a 3 * 3 window.

  Currently supported statistic type: 
  * corr(correlation)
* Example:
```sql
/*Calculate the monthly mean land surface temperature(TSURF) for 2010 based on the hourly data. */
SELECT month, Avg_S(Avg_T(grid)), Render(Avg_T(grid)) FROM MST1NXMLD 
WHERE variable = "TSURF" AND year = 2010 
GROUP BY month ORDER BY month
```