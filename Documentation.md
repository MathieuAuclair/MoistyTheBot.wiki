## moduleManager (manager.js)
#### sql (sqlSetup.js)
###### function 
* makeRequest(requestName < string >, param < string >, callBack< function >)
> return a sql query result
> * requestName is the name of the query, to see all query `SELECT * FROM QUERYLIST`
> * param is the parameter is used if query use a parameter `WHERE = <param>`
> * callBack is a function that is executed when the query is done
* formatSqlString(string < string >)
> set string to avoid SQL request error

***


#### pool (sqlPool.js)
###### function
* getPool()
> return a pool connection to database and create a connection to database if connection doesn't exist.