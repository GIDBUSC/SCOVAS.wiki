
For examples of how to submit a query, check query status and retrieve query result using the API, go to http://gis.cas.sc.edu/scovas/query_api_test.html

***

### Use this API to check the query status once the query is submitted.
Syntax
```sql
http://gis.cas.sc.edu/scovas/QueryClimate?operation=CheckStatus&uid=YourQueryId
```
Example<br>
http://gis.cas.sc.edu/scovas/QueryClimate?operation=CheckStatus&uid=1526041763034

### Use this API to retrieve the query result once the query status shows "Finished".
Syntax
```sql
Syntax: http://gis.cas.sc.edu/scovas/QueryClimate?operation=RetrieveResult&uid=YourQueryId
```
Example<br>
http://gis.cas.sc.edu/scovas/QueryClimate?operation=RetrieveResult&uid=1526041763034

### You can visualize/explore the result in the SCOVAS Portal.
Syntax
```sql
http://gis.cas.sc.edu/scovas?id=YourQueryId
```
Example<br>
http://gis.cas.sc.edu/scovas?id=1526041763034



