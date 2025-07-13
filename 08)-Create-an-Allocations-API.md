## Define the Web API Project
Execute the following commands from the main project folder to create a new web api app for trade allocations.
```
dotnet new webapi -n DistributedTransactions.AllocationsApi
dotnet sln add DistributedTransactions.AllocationsApi
dotnet add DistributedTransactions.AllocationsApi package Npgsql
dotnet add DistributedTransactions.AllocationsApi package Microsoft.AspNetCore.WebUtilities
dotnet add DistributedTransactions.AllocationsApi reference DistributedTransactions.Domain/DistributedTransactions.Domain.csproj
dotnet run --project DistributedTransactions.AllocationsApi
```

And create an index to support ordered keyset indexing to quickly retrieve paged data without offsets.
```
conn_str="postgresql://localhost:26257/allocations?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"

cockroach sql --url "$conn_str" -e """
CREATE INDEX idx_trades_date_symbol_quantity_id ON "Trades" ("Date", "Symbol" ASC, "Quantity" DESC, "Id" ASC);
CREATE INDEX ON "Trades" ("Date", "Symbol", "Direction", "Type", "NewType", "Destination", "NewDestination") STORING ("Quantity");
"""
```

## Multi-Platform App UI Project
Execute the following commands from the main project folder to create a new multi-platform app UI for trade allocations.  We will use this to test keyset pagination.
```
sudo dotnet workload install maui
dotnet new maui -n DistributedTransactions.TradeViewer
cd DistributedTransactions.TradeViewer
dotnet build -t:Run -f net8.0-maccatalyst
```