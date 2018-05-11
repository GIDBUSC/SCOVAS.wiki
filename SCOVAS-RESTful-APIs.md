
For examples of how to submit a query, check query status and retrieve query result using the API, go to http://gis.cas.sc.edu/scovas/query_api_test.html

***

* RESTful API for checking the query status once the query is submitted.
```sql
Syntax: http://gis.cas.sc.edu/scovas/QueryClimate?operation=CheckStatus&uid=YourQueryId
```
Example: http://gis.cas.sc.edu/scovas/QueryClimate?operation=CheckStatus&uid=1526041763034

* RESTful API for retrieving the query result once the query status shows "Finished".
```sql
Syntax: http://gis.cas.sc.edu/scovas/QueryClimate?operation=RetrieveResult&uid=YourQueryId
```
Example: http://gis.cas.sc.edu/scovas/QueryClimate?operation=RetrieveResult&uid=1526041763034

* You can visualize/explore the result in the SCOVAS Portal.
```sql
http://gis.cas.sc.edu/scovas?id=YourQueryId
```
Example: http://gis.cas.sc.edu/scovas?id=1526041763034



