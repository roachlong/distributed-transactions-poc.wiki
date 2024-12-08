## Database Certificate
In the environment configuration we initially deployed our database as an insecure cluster, but we'l want to use a secure cluster so we can insert connection management between the application components and our database using a tool called pgbouncer.

1) Create a directory to hold our self-signed certificate ```mkdir -p certs my-safe-directory```
1) Then run the cockroach commands to generate the certs.
```
cockroach cert create-ca --certs-dir=certs --ca-key=my-safe-directory/ca.key
cockroach cert create-node localhost 127.0.0.1 $(hostname) --certs-dir=certs --ca-key=my-safe-directory/ca.key
cockroach cert create-client root --certs-dir=certs --ca-key=my-safe-directory/ca.key
```

Copy the client certs into the default location for postgres on Mac
```
cp certs/client.root.crt ~/.postgresql/root.crt
cp certs/client.root.key ~/.postgresql/postgresql.key
```
Or on Windows
```
cp certs\client.root.crt $env:APPDATA\.postgresql\root.crt
cp certs\client.root.key $env:APPDATA\.postgresql\postgresql.key
```

Then restart your single node instance with the new certs.
```
cockroach start-single-node --certs-dir=./certs --store=./data
```

And create a new admin user for your cluster.  **Note**: with Windows PowerShell use two pairs of double quotes around me, i.e. ``` ""me"" ```
```
cockroach sql --certs-dir ./certs --url "postgresql://localhost:26257/defaultdb?sslmode=verify-full" -e """
CREATE ROLE "me" WITH LOGIN PASSWORD 'secret';
GRANT admin TO me;
"""
```
Now you can log into the cockroachdb console for your secure cluster using the credentials you provided above at https://localhost:8080/

## Data Models
The PoC uses EF Core's code first approach to define our data models and leverages object model hierarchies to enforce conformity.  All object models inherit from a BaseDomainModel, which includes a Guid Id field for the primary key of every table along with some additional fields for audit capabilities.  Each data mart also includes an empty database specific DomainModel class that is simply used as a tag to segregate the configuration classes when setting up the context for each database.

Open a terminal in Visual Studio Code ``` Ctrl+` ``` and execute each of the entity framework (ef) commands below to initialize the databases for the distributed transactions PoC from the DistributedTransactions.Console app folder.
```
cd DistributedTransactions.Console
```

## Database URL
Before migrating the data models into the database we need to set an environment variable for the database url using the credentials you provided above. On Mac
```
export DATABASE_URL="postgresql://me:secret@localhost:26257/defaultdb?sslmode=require"
```
Or on Windows
```
$env:DATABASE_URL = "postgresql://me:secret@localhost:26257/defaultdb?sslmode=require"
```

## Reference Data Mart
```
dotnet ef database update --context ReferenceDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```
We picked up a small list of securities for our reference data from [Nasdaq's Screener](https://www.nasdaq.com/market-activity/stocks/screener) for stocks traded on NYSE with a market cap greater than $200B.  These initial security details were loaded into our reference database with a configuration file, additional ones can be added as needed, per below.
```
> INSERT INTO reference."Assets" ("AssetClass", "Symbol", "Name", "MarketCap", "Country", "IPOYear", "Industry", "Sector")
VALUES ('Equity', 'AAPL', 'Apple Inc. Common Stock', 3449733125060.00, 'United States', 1980, 'Technology', 'Computer Manufacturing');
```
The reference data mart contains one table to hold information on different assets with the columns and indexes described below.
```
CREATE TABLE public."Assets" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Name" STRING NOT NULL,
  "MarketCap" FLOAT8 NULL,
  "Country" STRING NULL,
  "IPOYear" INT8 NULL,
  "Sector" STRING NULL,
  "Industry" STRING NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_Assets" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_Assets_AssetClass_Symbol" ("AssetClass" ASC, "Symbol" ASC)
)
```

## Market Data Mart
```
dotnet ef database update --context MarketDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```
We grabbed the historical pricing data for the reference securities from GoogleFinance using a formula similar to below in GoogleSheets.
```
=GOOGLEFINANCE("BAC", "all", "1970-01-01", "2024-11-14", "DAILY")
```
The historical pricing files for the 35 securities we preloaded are available in the prices/20241114 folder.  The market data mart contains one table to hold daily prices for assets with the columns and indexes described below.
```
CREATE TABLE public."Prices" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "Open" FLOAT8 NOT NULL,
  "High" FLOAT8 NOT NULL,
  "Low" FLOAT8 NOT NULL,
  "Close" FLOAT8 NOT NULL,
  "Volume" INT8 NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_Prices" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_Prices_AssetClass_Symbol_Date" ("AssetClass" ASC, "Symbol" ASC, "Date" ASC)
)
```

## Holdings Data Mart
```
dotnet ef database update --context HoldingsDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```
The holdings data mart contains a few tables to store basic information on portfolio holdings.  The portfolio managers table contains arbitrary names, which are used along with strategies to segregate portfolios into groups.
```
CREATE TABLE public."PortfolioManagers" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "Name" STRING NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_PortfolioManagers" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_PortfolioManagers_Name" ("Name" ASC)
)
```
The portfolios table contains the following columns and indexes.
```
CREATE TABLE public."Portfolios" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "AccountNum" STRING NOT NULL,
  "ManagerId" UUID NOT NULL,
  "OpenedOn" TIMESTAMPTZ NOT NULL,
  "Cash" DECIMAL(17,2) NOT NULL,
  "Strategy" INT8 NOT NULL,
  "Eligible" BOOL NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_Portfolios" PRIMARY KEY ("Id" ASC),
  CONSTRAINT "FK_Portfolios_PortfolioManagers_ManagerId" FOREIGN KEY ("ManagerId") REFERENCES public."PortfolioManagers"("Id") ON DELETE CASCADE,
  UNIQUE INDEX "IX_Portfolios_AccountNum" ("AccountNum" ASC),
  INDEX "IX_Portfolios_ManagerId" ("ManagerId" ASC)
)
```
And positions will contain the following information.
```
CREATE TABLE public."Positions" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Quantity" INT8 NOT NULL,
  "Price" DECIMAL(17,2) NOT NULL,
  "Value" DECIMAL(17,2) NOT NULL AS ("Quantity" * "Price") STORED,
  "Allocation" DECIMAL(5,2) NOT NULL,
  "PortfolioId" UUID NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_Positions" PRIMARY KEY ("Id" ASC),
  CONSTRAINT "FK_Positions_Portfolios_PortfolioId" FOREIGN KEY ("PortfolioId") REFERENCES public."Portfolios"("Id"),
  INDEX "IX_Positions_PortfolioId" ("PortfolioId" ASC)
)
```

## Orders Data Mart
```
dotnet ef database update --context OrdersDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```
The orders data mart is used to structure groups of related account positions into blocks that can be submitted to the market for fulfillment.  We'll start with rebalancing groups that organize portfolios by asset class, manager and strategy.
```
CREATE TABLE public."RebalancingGroups" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "GroupNumber" INT8 NOT NULL,
  "AssetClass" STRING NOT NULL,
  "ManagerName" STRING NOT NULL,
  "Strategy" INT8 NOT NULL,
  "AccountNumbers" STRING[] NOT NULL,
  "SecuritySymbols" STRING[] NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_RebalancingGroups" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_RebalancingGroups_AssetClass_ManagerName_Strategy" ("AssetClass" ASC, "ManagerName" ASC, "Strategy" ASC),
  UNIQUE INDEX "IX_RebalancingGroups_GroupNumber" ("GroupNumber" ASC)
)
```
Then a rebalancing group can issue requests for eligible portfolios on a daily basis.
```
CREATE TABLE public."RebalancingRequests" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "RequestNumber" INT8 NOT NULL,
  "GroupNumber" INT8 NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_RebalancingRequests" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_RebalancingRequests_GroupNumber_Date" ("GroupNumber" ASC, "Date" ASC),
  UNIQUE INDEX "IX_RebalancingRequests_RequestNumber" ("RequestNumber" ASC)
)
```
Which are broken down into individual security level requests.
```
CREATE TABLE public."RebalancingSecurities" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "RequestNumber" INT8 NOT NULL,
  "GroupNumber" INT8 NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "AccountNumbers" STRING[] NOT NULL,
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_RebalancingSecurities" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_RebalancingSecurities_RequestNumber_Symbol" ("RequestNumber" ASC, "Symbol" ASC)
)
```
For each request, the securities tied to the group are analyzed across accounts for drift and the results are stored in the customer orders table.
```
CREATE TABLE public."CustomerOrders" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "AccountNum" STRING NOT NULL,
  "PositionId" UUID NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "RequestNumber" INT8 NOT NULL,
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "Direction" INT8 NOT NULL,
  "Destination" INT8 NOT NULL,
  "Type" INT8 NOT NULL,
  "Restriction" INT8 NOT NULL,
  "Quantity" INT8 NOT NULL,
  "Filled" INT8 NOT NULL DEFAULT 0:::INT8,
  "Cancelled" INT8 NOT NULL DEFAULT 0:::INT8,
  "Needed" INT8 NOT NULL AS (("Quantity" - "Filled") - "Cancelled") STORED,
  "Price" DECIMAL(17,2) NULL,
  "Amount" DECIMAL(17,2) NULL AS ("Filled" * "Price") STORED,
  CONSTRAINT "PK_CustomerOrders" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_CustomerOrders_RequestNumber_PositionId" ("RequestNumber" ASC, "PositionId" ASC)
)
```
And those customer orders are then aggregated by request number and security details into block orders.
```
CREATE TABLE public."BlockOrders" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "Code" STRING NOT NULL,
  "Allocated" INT8 NOT NULL DEFAULT 0:::INT8,
  "Accounts" INT8 NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "RequestNumber" INT8 NOT NULL,
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "Direction" INT8 NOT NULL,
  "Destination" INT8 NOT NULL,
  "Type" INT8 NOT NULL,
  "Restriction" INT8 NOT NULL,
  "Quantity" INT8 NOT NULL,
  "Filled" INT8 NOT NULL DEFAULT 0:::INT8,
  "Cancelled" INT8 NOT NULL DEFAULT 0:::INT8,
  "Needed" INT8 NOT NULL AS (("Quantity" - "Filled") - "Cancelled") STORED,
  "Price" DECIMAL(17,2) NULL,
  "Amount" DECIMAL(17,2) NULL AS ("Filled" * "Price") STORED,
  CONSTRAINT "PK_BlockOrders" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_BlockOrders_Code_Date" ("Code" ASC, "Date" ASC),
  UNIQUE INDEX "IX_BlockOrders_RequestNumber_Symbol_Direction" ("RequestNumber" ASC, "Symbol" ASC, "Direction" ASC)
)
```

## Trades Data Mart
```
dotnet ef database update --context TradesDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```
The trades data mart is used to record simulated trade activity and contains three very similar tables.  One for executed trades.
```
CREATE TABLE public."ExecutedTrades" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ActivityType" INT8 NOT NULL DEFAULT 1:::INT8,
  "BlockOrderCode" STRING NOT NULL,
  "BlockOrderSeqNum" INT8 NOT NULL,
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "Direction" INT8 NOT NULL,
  "Destination" INT8 NOT NULL,
  "Type" INT8 NOT NULL,
  "Restriction" INT8 NOT NULL,
  "Quantity" INT8 NULL,
  "Price" DECIMAL(17,2) NULL,
  "Amount" DECIMAL(17,2) NULL AS ("Quantity" * "Price") STORED,
  CONSTRAINT "PK_ExecutedTrades" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_ExecutedTrades_BlockOrderCode_BlockOrderSeqNum_Date" ("BlockOrderCode" ASC, "BlockOrderSeqNum" ASC, "Date" ASC)
)
```
Another for busted or cancelled trades.
```
CREATE TABLE public."BustedTrades" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "CancelledQuantity" INT8 NOT NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ActivityType" INT8 NOT NULL DEFAULT 0:::INT8,
  "BlockOrderCode" STRING NOT NULL,
  "BlockOrderSeqNum" INT8 NOT NULL,
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "Direction" INT8 NOT NULL,
  "Destination" INT8 NOT NULL,
  "Type" INT8 NOT NULL,
  "Restriction" INT8 NOT NULL,
  "Quantity" INT8 NULL,
  "Price" DECIMAL(17,2) NULL,
  "Amount" DECIMAL(17,2) NULL AS ("Quantity" * "Price") STORED,
  CONSTRAINT "PK_BustedTrades" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_BustedTrades_BlockOrderCode_BlockOrderSeqNum_Date" ("BlockOrderCode" ASC, "BlockOrderSeqNum" ASC, "Date" ASC)
)
```
And a third for replaced or amended trades.
```
CREATE TABLE public."ReplacedTrades" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "NewDestination" INT8 NULL,
  "NewType" INT8 NULL,
  "NewRestriction" INT8 NULL,
  "NewQuantity" INT8 NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ActivityType" INT8 NOT NULL DEFAULT 2:::INT8,
  "BlockOrderCode" STRING NOT NULL,
  "BlockOrderSeqNum" INT8 NOT NULL,
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "Direction" INT8 NOT NULL,
  "Destination" INT8 NOT NULL,
  "Type" INT8 NOT NULL,
  "Restriction" INT8 NOT NULL,
  "Quantity" INT8 NULL,
  "Price" DECIMAL(17,2) NULL,
  "Amount" DECIMAL(17,2) NULL AS ("Quantity" * "Price") STORED,
  CONSTRAINT "PK_ReplacedTrades" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_ReplacedTrades_BlockOrderCode_BlockOrderSeqNum_Date" ("BlockOrderCode" ASC, "BlockOrderSeqNum" ASC, "Date" ASC)
)
```

## Allocations Data Mart
```
dotnet ef database update --context AllocationsDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```
And finally for the allocations data mart we have one table for the purpose of capturing trades ahead of further processing in the allocations workflow.
```
CREATE TABLE public."Trades" (
  "Id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "ActivityType" INT8 NOT NULL,
  "BlockOrderCode" STRING NOT NULL,
  "BlockOrderSeqNum" INT8 NOT NULL,
  "AssetClass" STRING NOT NULL,
  "Symbol" STRING NOT NULL,
  "Date" TIMESTAMPTZ NOT NULL,
  "Direction" INT8 NOT NULL,
  "Destination" INT8 NOT NULL,
  "Type" INT8 NOT NULL,
  "Restriction" INT8 NOT NULL,
  "Quantity" INT8 NULL,
  "Price" DECIMAL(17,2) NULL,
  "Amount" DECIMAL(17,2) NULL AS ("Quantity" * "Price") STORED,
  "CancelledQuantity" INT8 NULL,
  "NewDestination" INT8 NULL,
  "NewType" INT8 NULL,
  "NewRestriction" INT8 NULL,
  "NewQuantity" INT8 NULL,
  "CreatedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "CreatedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  "ModifiedOn" TIMESTAMPTZ NOT NULL DEFAULT now():::TIMESTAMPTZ,
  "ModifiedBy" STRING NOT NULL DEFAULT 'system':::STRING,
  CONSTRAINT "PK_Trades" PRIMARY KEY ("Id" ASC),
  UNIQUE INDEX "IX_Trades_BlockOrderCode_BlockOrderSeqNum_Date" ("BlockOrderCode" ASC, "BlockOrderSeqNum" ASC, "Date" ASC)
)
```

## Connection Pool
TBD