## The Use Case
Now that we've created our customer and block orders, which we've submitted to our simulated market for execution, and we've captured the trade responses, it's time to fill our block orders as the amounts are drawn down in our simulation.  In order to accomplish this we'll create another console app that will perform the following actions:
* listen for trade allocations that were captured in the previous step of our TOP (Transactional Outbox Pipeline)
* maintain the order of trade allocations so that executions, amendments and cancels are handled accordingly
* identify the block order associated with the trade and update the filled amount along with the prorated price

**NOTE**: that this will publish a new message on our block-orders topic through CDC and we'll need to amend our trade execution module to only listen for **new** block orders, which will require some additional configuration and a small code change.

## Block Order CDC Changes
From the [Changefeed Jobs](https://localhost:8080/#/jobs?type=5) list of the CRDB console locate the BlockOrders and copy the Job ID, i.e. 1030754170915160065.  Then create variables in your local terminal or PowerShell.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
conn_str="postgresql://localhost:26257/defaultdb?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"
job_id="1030754170915160065"
```

Next execute the commands below to pause and cancel the current job.
```
cockroach sql --url "$conn_str" -e "pause job $job_id;"
cockroach sql --url "$conn_str" -e "cancel job $job_id;"
```

Now we can recreate the BlockOrders changefeed job with the diff option, which will allow us to determine if a record has been inserted or updated based on the contents of the "before" attribute in the CDC message.
```
cockroach sql --url "$conn_str" -e """
CREATE CHANGEFEED FOR TABLE orders.\"BlockOrders\"
INTO 'kafka://localhost:9092?topic_name=block-orders'
WITH diff;
"""
```

## Trade Simulator Changes
The trade execution program listens for block orders and simulates trades based on the details of the block.  However, we don't want to simulate a new batch of trades every time a block is updated, so we need to make a small change in the .NET console app to filter any block order messages for existing blocks, i.e. where the "before" attribute in the CDC message is not empty.  You can find the logic that determines if a message json is valid in the SimulateTrades method of the TradeExecutionProgram.cs file and add the json["before] expression to the conditional logic.
```
// if a valid message was received then process it
if (json != null && json["after"] != null && json["before"] == null) {
    ...
}
```

## CDC for Trade Allocations
In the current state of the pipeline simulated trades are published to a trade-executions topic which are consumed by the trade capture program and written to the allocations database.  We now want to publish those to a trade-allocations topic so that we can process trade fills downstream.  First we'll create the new topic.
```
kafka-topics --bootstrap-server localhost:9092 --create --topic trade-allocations
```

After the topic is created you can describe the topic to confirm the configuration information
```
kafka-topics --bootstrap-server localhost:9092 --describe --topic trade-allocations
```

We'll configure the data for our trade allocations to be published into the Kafka trade-allocations topic after each change is committed to the database.  We care about the transaction order of each block order code, so we'll use the key_column field to determine which partition a trade is written to for a specific BlockOrderCode.  The order of the transactions against that BlockOrderCode are guaranteed, but the order of transactions across distinct BlockOrderCodes may not be, which is why we specify the unordered flag at the end of the command.  **Note**: with Windows PowerShell use two pairs of double quotes around each of the table names, i.e. ```\""Trades\""```
```
cockroach sql --url "$conn_str" -e """
CREATE CHANGEFEED FOR TABLE allocations.\"Trades\"
INTO 'kafka://localhost:9092?topic_name=trade-allocations'
WITH key_column='BlockOrderCode', unordered;
"""
```

## Trade Fills Database Table
We'll want to create a new table in our orders schema to track the completion of trade fills and avoid issues related to duplicate message delivery.  Define a TradeFill object class in our DistributedTransactions.Domain/Order package with the following fields.
```
public string BlockOrderCode { get; set; }
public int BlockOrderSeqNum { get; set; }
public DateTime Date { get; set; }
public long? FilledQuantity { get; set; }
public double? Price { get; set; }
public long? CancelledQuantity { get; set; }
public OrderDestination? NewDestination { get; set; }
public OrderType? NewType { get; set; }
public OrderRestriction? NewRestriction { get; set; }
public long? NewQuantity { get; set; }
```

Then add a TradeFills DbSet to our OrdersDbContext and a TradeFillsConfiguration class that creates a unique index on the required BlockOrderCode, BlockOrderSeqNum, and Date fields.

Before migrating the data model into the database we need to set an environment variable for the database url using the credentials you provided when the database was created. On Mac
```
export DATABASE_URL="postgresql://me:secret@localhost:26257/defaultdb?sslmode=require"
```

Or on Windows
```
$env:DATABASE_URL = "postgresql://me:secret@localhost:26257/defaultdb?sslmode=require"
```

Now we can create a new migration file for the database change and update our schema.
```
cd DistributedTransactions.Console
dotnet ef migrations add TradeFillsTable --context OrdersDbContext --startup-project ./ --project ../DistributedTransactions.Data/
dotnet ef database update --context OrdersDbContext --startup-project ./ --project ../DistributedTransactions.Data/
```
**Note**: you may need to remove any AlterColumn statements from the migration file before executing the update and that example code for the for the [TradeFill Model](https://github.com/roachlong/distributed-transactions-poc/tree/develop/DistributedTransactions.Domain/Orders/TradeFill.cs), [Configuration Class](https://github.com/roachlong/distributed-transactions-poc/tree/develop/DistributedTransactions.Data/Configurations/TradeFillConfiguration.cs) and [Migration File](https://github.com/roachlong/distributed-transactions-poc/tree/develop/DistributedTransactions.Data/Migrations/OrdersDb/20241228191328_TradeFillsTable.cs) is available in the develop branch of our source repository.

## Trade Fills Console App
Execute the following commands from the main project folder to create a new console app for the trade fills consumer.
```
dotnet new console -o DistributedTransactions.TradeFills
dotnet sln add DistributedTransactions.TradeFills
cd DistributedTransactions.TradeFills/
sudo dotnet add package Microsoft.EntityFrameworkCore
sudo dotnet add package Microsoft.EntityFrameworkCore.Design
sudo dotnet add package Microsoft.EntityFrameworkCore.Relational
sudo dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
sudo dotnet add package Confluent.Kafka
dotnet add reference ../DistributedTransactions.Data/DistributedTransactions.Data.csproj
```

Add a TradeFillsConfig.cs file for the ConsumerConfig with the following properties.
```
BootstrapServers = "localhost:9092",
GroupId = $"TradeFills-{partition}",
AutoOffsetReset = AutoOffsetReset.Earliest,
EnableAutoCommit = true,
EnableAutoOffsetStore = false
```
**Note** that the example code is available in the [develop branch](https://github.com/roachlong/distributed-transactions-poc/tree/develop/DistributedTransactions.TradeFills/TradeFillsConfig.cs) of our source repository.

Implement a method in OrdersDbContext that updates block orders with new trade fills by:
1) use list comprehension with a common table expression to execute a batch of inserts as at CTE
1) ignore any conflicts on insert (duplicates) and return all fields for all records to be used in the update
1) and update how much was Filled and update the prorated Price when FilledQuantity is not null
1) and update how much was Cancelled when CancelledQuantity is not null
1) and update the Destination / Type / Restriction / Quantity when the New value is not null
1) based on the BlockOrder Code and Date matching the records in the BlockOrders table

**Note** that the example code is available in the [develop branch](https://github.com/roachlong/distributed-transactions-poc/tree/develop/DistributedTransactions.Data/OrdersDbContext.cs) of our source repository.

Rename Program.cs to TradeFillsProgram.cs and implement the following:
1) create an async method to run the program
1) hard-code the configuration for the topic and consumer behavior
1) define a listener for graceful shutdown
1) create and execute consumer tasks based on the number of partitions
1) and wait for the consumer tasks to complete

You'll want to implement the following for the execution of each consumer task:
1) launch the consumer to run inside an asynchronous task
1) initialize an internal trade fills buffer and TradeFillsConfig
1) run until process is cancelled or consecutive exceptions exceeds max retires
1) establish a consumer and assign it to a designated topic partition
1) listen for new trade allocation messages and covert to a trade fill in the internal buffer
1) flush the buffer to the database using a new OrdersDbContext method for trade fills

We should also leverage manual offset store for Kafka message consumption so that we can appropriately acknowledge the last offset message when we complete a batch update for our trade fills.  Note the use of the auto commit and offset store properties in our TradeFill topic configuration.  Then apply the consumer StoreOffset whenever the internal buffer is flushed and data is written to the database.

**Note** that the example code is available in the [develop branch](https://github.com/roachlong/distributed-transactions-poc/tree/develop/DistributedTransactions.TradeFills/TradeFillsProgram.cs) of our source repository.

## Verify the Flow
When we build and execute the app we should see trade allocations consumed by the app from previous tests and then updates for trade fills published in the block orders table.  **Note**: with Windows PowerShell use ```$env:``` instead of ```export```.
```
dotnet build
export DATABASE_URL="postgresql://me:secret@localhost:26257/orders?sslmode=require"
dotnet DistributedTransactions.TradeFills/bin/Debug/net8.0/DistributedTransactions.TradeFills.dll
```

To restart the test flow you can delete data from the following tables.
```
delete from orders."TradeFills" where "BlockOrderSeqNum" <> -1;
delete from allocations."Trades" where "Type" <> -1;
delete from trades."BustedTrades" where "Type" <> -1;
delete from trades."ExecutedTrades" where "Type" <> -1;
delete from trades."ReplacedTrades" where "Type" <> -1;
delete from orders."CustomerOrders" where "Type" <> -1;
delete from orders."BlockOrders" where "Type" <> -1;
delete from orders."RebalancingSecurities" where "RequestNumber" <> -1;
delete from orders."RebalancingRequests" where "RequestNumber" <> -1;

```
Then recreate the topics from the Kafka UI and initialize a new rebalancing request following the steps [here](https://github.com/roachlong/distributed-transactions-poc/wiki/06\)-Initialize-the-Workflow#create-rebalancing-requests).