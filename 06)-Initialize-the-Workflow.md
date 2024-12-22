## Rebalancing Groups
Now that we have some static data defined we can simulate the rebalancing phase to calculate drift and generate customer orders.  But first we'll need to update the rebalancing groups and create the rebalancing requests for the given market date.  This requires a lookup to aggregate portfolios by asset class, portfolio manager and strategy.  To help with the lookup of eligible portfolios and groups we'll want to create a secondary index on the lookup tables.  First let's save the connection string for our database in a terminal shell variable.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
conn_str="postgresql://localhost:26257/orders?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"
```

## Secondary Indexes
If we run the explain plan below as an example of the portfolio group aggregation you'll notice a lot of lookup joins between secondary indexes and primary key ranges.  **Note**: with Windows PowerShell use two pairs of double quotes around each of the table and field names, i.e. ``` \""Name\"" ```
```
cockroach sql --url "$conn_str" -e """
explain analyze
select x.\"AssetClass\", m.\"Name\" as \"ManagerName\", p.\"Strategy\",
       array_agg(distinct p.\"AccountNum\") as \"AccountNumbers\",
       array_agg(distinct x.\"Symbol\") as \"SecuritySymbols\"                                
from holdings.\"Portfolios\" p                                                                                                  
join holdings.\"PortfolioManagers\" m on m.\"Id\" = p.\"ManagerId\"                                                                 
join holdings.\"Positions\" x on x.\"PortfolioId\" = p.\"Id\"                                                                       
where p.\"Eligible\" = true
  and p.\"OpenedOn\" <= '2024-11-14'                                                                                              
group by x.\"AssetClass\", m.\"Name\", p.\"Strategy\";
"""
```

We can alleviate several of these lookups with indexes on the foreign key fields that store the additional columns required for the aggregation logic.  **Note**: with Windows PowerShell use two pairs of double quotes around each of the table and field names, i.e. ``` \""Portfolios\"" ```
```
cockroach sql --url "$conn_str" -e """
CREATE INDEX ON holdings.\"Portfolios\" (\"ManagerId\", \"Eligible\", \"OpenedOn\") storing (\"Strategy\", \"AccountNum\");
CREATE INDEX ON holdings.\"Positions\" (\"PortfolioId\") storing (\"AssetClass\", \"Symbol\");
"""
```

## Topic Consumers
Before we create the rebalancing requests we should start our consumer applications in separate terminal windows.  These consumer apps will run indefinitely until they are cancelled with ```Ctrl+C```.

1) **Rebalance Request** will listen for rebalancing requests coming from Create Requests query below on the rebalancing-requests topic and split them into individual Security Requests and writes them to the RebalancingSecurities table in the orders database.  **Note**: with Windows PowerShell use ```$env:``` instead of ```export```.
```
export DATABASE_URL="postgresql://me:secret@localhost:26257/orders?sslmode=require"
dotnet DistributedTransactions.RebalanceRequest/bin/Debug/net8.0/DistributedTransactions.RebalanceRequest.dll
```

2) **Security Request** will listen for security requests coming from the Rebalance Request processor on the security-requests topic and calculate customer drifts that will be aggregated into block orders and written to the BlockOrders table in the orders database.  **Note**: with Windows PowerShell use ```$env:``` instead of ```export```.
```
export DATABASE_URL="postgresql://me:secret@localhost:26257/orders?sslmode=require"
dotnet DistributedTransactions.SecurityRequest/bin/Debug/net8.0/DistributedTransactions.SecurityRequest.dll
```

3) **Trade Execution** will listen for block orders coming from the Security Request processor on the block-orders topic and simulate trade executions that will draw down on the block orders and write the results to the Busted, Replaced or ExecutedTrades tables in the trades database.  **Note**: with Windows PowerShell use ```$env:``` instead of ```export```.
```
export DATABASE_URL="postgresql://me:secret@localhost:26257/trades?sslmode=require"
dotnet DistributedTransactions.TradeExecution/bin/Debug/net8.0/DistributedTransactions.TradeExecution.dll
```

4) **Trade Capture** will listen for messages coming from the Trade Execution simulator on the trade-executions topic and write them to the Trades table in the allocations database.  **Note**: with Windows PowerShell use ```$env:``` instead of ```export```.
```
export DATABASE_URL="postgresql://me:secret@localhost:26257/allocations?sslmode=require"
dotnet DistributedTransactions.TradeCapture/bin/Debug/net8.0/DistributedTransactions.TradeCapture.dll
```

## Create Rebalancing Requests
Now we can aggregate eligible portfolios to define rebalancing groups by asset class, manager and strategy.  But before we do we need to select a market date.  We can get a list of open dates for our eligible portfolios with the query below.  **Note**: with Windows PowerShell use two pairs of double quotes around each of the table and field names, i.e. ``` \""Portfolios\"" ```
```
cockroach sql --url "$conn_str" -e """
select to_char(\"OpenedOn\", 'YYYY') as \"Year\",
       max(\"OpenedOn\") as \"LastOpen\",
       count(\"Id\") as \"NumPortfolios\"
from holdings.\"Portfolios\"
where \"Eligible\" = true
group by 1
order by 1; 
"""
```

Then we can define a variable for the market date that we'll use to rebalance portfolios against.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
market_date="2024-11-14"
```

This might be a job that kicks off every day with the current date, but for the PoC we can do this with a query using the cockroach sql shell command below.  **Note**: with Windows PowerShell use use two pairs of double quotes around each of the table and field names, i.e. ``` \""AssetClass\"" ```.
```
cockroach sql --url "$conn_str" -e """
with market_date as (
    select cast('$market_date' as date) as value
),
aggregation as (
    select x.\"AssetClass\", m.\"Name\" as \"ManagerName\", p.\"Strategy\",
           array_agg(distinct p.\"AccountNum\") as \"AccountNumbers\",
           array_agg(distinct x.\"Symbol\") as \"SecuritySymbols\"
    from holdings.\"Portfolios\" p
    join holdings.\"PortfolioManagers\" m on m.\"Id\" = p.\"ManagerId\"
    join holdings.\"Positions\" x on x.\"PortfolioId\" = p.\"Id\"
    where p.\"Eligible\" = true
      and cast(p.\"OpenedOn\" as Date) <= (select value from market_date)
    group by x.\"AssetClass\", m.\"Name\", p.\"Strategy\"
),
groups as (
    insert into \"RebalancingGroups\" (
        \"AssetClass\", \"ManagerName\", \"Strategy\", \"AccountNumbers\", \"SecuritySymbols\"
    )
    select \"AssetClass\",
           \"ManagerName\",
           \"Strategy\",
           \"AccountNumbers\",
           \"SecuritySymbols\"
    from aggregation
    on conflict (\"AssetClass\", \"ManagerName\", \"Strategy\") 
    do update set
        \"AccountNumbers\" = excluded.\"AccountNumbers\",
        \"SecuritySymbols\" = excluded.\"SecuritySymbols\"
    returning \"GroupNumber\"
)
insert into \"RebalancingRequests\" (\"GroupNumber\", \"Date\")
select \"GroupNumber\", (select value from market_date)
from groups
on conflict do nothing;
"""
```

We can view some sample data with the following queries.  **Note**: with Windows PowerShell use use two pairs of double quotes around each of the table names, i.e. ``` \""RebalancingGroups\"" ```.
```
cockroach sql --url "$conn_str" -e "select * from \"RebalancingGroups\" limit 5;"
cockroach sql --url "$conn_str" -e "select * from \"RebalancingRequests\" limit 5;"
```
But you should also see the rebalancing requests show up in the Kafka UI at http://localhost:8088/ui/clusters/local/all-topics/rebalancing-requests.  And if all the topic consumers are running then you should see the entire process of security decomposition, order flow, trade execution and capture all the way to the Trades table in the allocations database.