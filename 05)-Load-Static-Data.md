## Market Prices
The files in the prices/20241114 folder contain historical pricing data downloaded from GoogleFinance.  This is just static data for the PoC that will be used for various steps in the distributed transaction workflow, and doesn't require a transactional outbox.  We could use the current day open prices or prior day closing prices to calculate portfolio drift.  And we can use the high and low price range to randomly select a price for simulated trade executions on a given market date.

## Load Prices
To load market data for a specific asset class into cockroachdb you'll need the connection string to your database, as well as a few other properties described below to configure the load.
* num_connections: we'll distribute the load across a number of processes
* num_files: the number of market data files that need to be loaded, which should be a multiple of num_connections
* asset_class: the type of security, we can only load one asset class at a time
* batch_size: we'll process the load in micro-batches with this number of records per transaction
* data_folder: the location of the files that need to be loaded, which should contain the num_files indicated above

We'll store this information as variables in the terminal shell window. On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
conn_str="postgresql://root@localhost:26257/market?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"
num_connections=5
num_files=35
asset_class="Equity"
batch_size=128
data_folder="./prices/20241114"
```

Then we can use our dbworkload script to load the prices.  **Note**: with Windows PowerShell replace each backslash double quote(\\") with a pair of double quotes around the json properties, i.e. ``` ""asset_class"": ""$asset_class"" ```
```
dbworkload run -w load_prices.py -c $num_connections -i $num_files --uri "$conn_str" --args "{
        \"asset_class\": \"$asset_class\",
        \"batch_size\": $batch_size,
        \"data_folder\": \"$data_folder\"
    }"
```

And view some sample data with the following query.  **Note**: with Windows PowerShell use two pairs of double quotes around the table name, i.e. ``` \""Prices\"" ```
```
cockroach sql --url "$conn_str" -e "select * from \"Prices\" limit 5;"
```

## Portfolio Holdings
This is more static data that will be used to derive valuations and to orchestrate the rebalancing process.  We can leverage dbworkload to create random portfolios with an account number, portfolio manager, strategy, cash amount and list of security holdings. The list of security holdings will be limited to security prices available on the simulated portfolio opening date.

## Load Portfolios
To create and load portfolio information into cockroachdb you'll need the connection string to your database, as well as a couple properties described below to configure the load.
* num_connections: we'll distribute the load across a number of processes
* num_portfolios: the number of portfolios that need to be created, which should be a multiple of num_connections

We'll store this information as variables in the terminal shell window. On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
conn_str="postgresql://root@localhost:26257/holdings?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"
num_connections=10
num_portfolios=10000
```

Then we can use our dbworkload script to create the portfolios.
```
dbworkload run -w create_portfolios.py -c $num_connections -i $num_portfolios --uri "$conn_str"
```

And view some sample data with the following queries.  **Note**: with Windows PowerShell use two pairs of double quotes around each of the table names, i.e. ``` \""PortfolioManagers\"" ```
```
cockroach sql --url "$conn_str" -e "select * from \"PortfolioManagers\" limit 5;"
cockroach sql --url "$conn_str" -e "select * from \"Portfolios\" limit 5;"
cockroach sql --url "$conn_str" -e "select * from \"Positions\" limit 5;"
```
