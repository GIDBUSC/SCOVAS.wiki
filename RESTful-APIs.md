
For examples of how to submit a query, check query status and retrieve query result using the API, go to http://gis.cas.sc.edu/scovas/query_api_test.html

***

* RESTful API for checking the query status once the query is submitted.
```sql
http://gis.cas.sc.edu/scovas/QueryClimate?operation=CheckStatus&uid=YourQueryId
```
* RESTful API for retrieving the query result once the query status shows "Finished".
```sql
http://gis.cas.sc.edu/scovas/QueryClimate?operation=RetrieveResult&uid=YourQueryId
```
* You can visualize/explore the result in the SCOVAS Portal.
```sql
http://gis.cas.sc.edu/scovas?uid=YourQueryId
```


