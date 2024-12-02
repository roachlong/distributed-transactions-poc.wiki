## Database Certificate
In the environment configuration we initially deployed our database as an insecure cluster, but we'l want to use a secure cluster so we can insert connection management between the application components and our database using a tool called pgbouncer.

## Data Models
The PoC uses EF Core's code first approach to define our data models and leverages object model hierarchies to enforce conformity.  All object models inherit from a BaseDomainModel, which includes a Guid Id field for the primary key of every table along with some additional fields for audit capabilities.  Each data mart also includes an empty database specific DomainModel class that is simply used as a tag to segregate the configuration classes when setting up the context for each database.

Open a terminal in Visual Studio Code ``` Ctrl+` ``` and execute each of the entity framework (ef) commands to initialize the databases for the distributed transactions PoC.

## Reference Data Mart
```
dotnet ef database update --context ReferenceDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```

## Market Data Mart
```
dotnet ef database update --context MarketDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```

## Holdings Data Mart
```
dotnet ef database update --context HoldingsDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```

## Orders Data Mart
```
dotnet ef database update --context OrdersDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```

## Trades Data Mart
```
dotnet ef database update --context TradesDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```

## Allocations Data Mart
```
dotnet ef database update --context AllocationsDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```

