## Transactional Outbox
CDC will provide the mechanism that will enable a guaranteed delivery data pipeline by linking multiple .Net console apps together in a synchronized workflow.  Each link in the chain will execute a single autonomous unit of work, which is persisted in the database with transactional integrity and passed onto the next worker via inter-process communication through a message broker.  This provides a simple decomposition of complex applications along transactional boundaries, guaranteed to be consistent after each process commits a configurable micro-batch of work.

## Kafka Configuration
There's a docker compose file in the kafka folder that we can use to launch our local instance of kafka, which will configure a single replica with 10 partitions.
```
cd kafka
docker-compose up --detach
cd ..
```
Once launched you can confirm the containers are up and running with ```docker ps```.  Then we can create our topics and you can investigate your Kafka cluster at http://localhost:8088/

## CDC Configuration
To create the change feed in cockroachdb you'll need the connection string to your database, as well as an organization with a temporary license, which we'll provide for the workshop.  We'll store this information as variables in the terminal shell window.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
conn_str="postgresql://localhost:26257/defaultdb?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"
organization="Workshop"
license="willBeProvided"
```

Next we can configure our cluster to enable CDC using the variables provided above.
```
cockroach sql --url "$conn_str" -e """
SET CLUSTER SETTING cluster.organization = '$organization';
SET CLUSTER SETTING enterprise.license = '$license';
SET CLUSTER SETTING kv.rangefeed.enabled = true;
"""
```

## Rebalancing Requests
For the initial Rebalancing use case we want to push requests onto a single topic that is used to kick off the process for rebalancing a portfolio group.
```
kafka-topics --bootstrap-server localhost:9092 --create --topic rebalancing-requests
```

After the topic is created you can describe the topic to confirm the configuration information
```
kafka-topics --bootstrap-server localhost:9092 --describe --topic rebalancing-requests
```

We'll configure the data for our rebalancing requests to be published onto the Kafka rebalancing-requests topic after each change is committed to the database.  **Note**: with Windows PowerShell use two pairs of double quotes around the table name, i.e. ``` \""RebalancingRequests\"" ```
```
cockroach sql --url "$conn_str" -e """
CREATE CHANGEFEED FOR TABLE orders.\"RebalancingRequests\"
INTO 'kafka://localhost:9092?topic_name=rebalancing-requests';
"""
```

## Security Requests
Rebalancing requests will be decomposed into individual security requests and published onto a single topic that is used to trigger drift analysis and generate customer orders.
```
kafka-topics --bootstrap-server localhost:9092 --create --topic security-requests
```

After the topic is created you can describe the topic to confirm the configuration information
```
kafka-topics --bootstrap-server localhost:9092 --describe --topic security-requests
```

We'll configure the data for our security requests to be published onto the Kafka security-requests topic after each change is committed to the database.  **Note**: with Windows PowerShell use two pairs of double quotes around the table name, i.e. ``` \""RebalancingSecurities\"" ```
```
cockroach sql --url "$conn_str" -e """
CREATE CHANGEFEED FOR TABLE orders.\"RebalancingSecurities\"
INTO 'kafka://localhost:9092?topic_name=security-requests';
"""
```

## Block Orders
Security requests will be evaluated at the account portfolio level and then aggregated into block orders that are published onto a single topic that is used to trigger simulated trade executions.
```
kafka-topics --bootstrap-server localhost:9092 --create --topic block-orders
```

After the topic is created you can describe the topic to confirm the configuration information
```
kafka-topics --bootstrap-server localhost:9092 --describe --topic block-orders
```

We'll configure the data for our block orders to be published onto the Kafka block-orders topic after each change is committed to the database.  **Note**: with Windows PowerShell use two pairs of double quotes around the table name, i.e. ``` \""BlockOrders\"" ```
```
cockroach sql --url "$conn_str" -e """
CREATE CHANGEFEED FOR TABLE orders.\"BlockOrders\"
INTO 'kafka://localhost:9092?topic_name=block-orders';
"""
```

## Trade Executions
For the initial Trade Capture use case we only have a single topic that is used to publish simulated trade executions.
```
kafka-topics --bootstrap-server localhost:9092 --create --topic trade-executions
```

After the topic is created you can describe the topic to confirm the configuration information
```
kafka-topics --bootstrap-server localhost:9092 --describe --topic trade-executions
```

We'll configure the data for our three types of simulated trade executions to be published into the Kafka trade-executions topic after each change is committed to the database.  **Note** that when we use the key_column field to determine which partition a trade is written to for a specific BlockOrderCode, the order of the transactions against that BlockOrderCode are guaranteed, but the order of transactions across distinct BlockOrderCodes may not be, which is why we specify the unordered flag at the end of the command.  **Note**: with Windows PowerShell use two pairs of double quotes around each of the table names, i.e. ``` \""BustedTrades\"" ```
```
cockroach sql --url "$conn_str" -e """
CREATE CHANGEFEED FOR TABLE trades.\"BustedTrades\", trades.\"ExecutedTrades\", trades.\"ReplacedTrades\"
INTO 'kafka://localhost:9092?topic_name=trade-executions'
WITH key_column='BlockOrderCode', unordered;
"""
```