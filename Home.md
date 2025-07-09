Welcome to the distributed-transactions-poc wiki!  The following pages provide information on how to setup and execute a distributed application architecture running on a single laptop.

1) [Environment Setup](https://github.com/roachlong/distributed-transactions-poc/wiki/01\)-Environment-Setup): We'll start with the tools you'll need to run the simulation 
1) [Project Setup](https://github.com/roachlong/distributed-transactions-poc/wiki/02\)-Project-Setup): And confirm the project builds and runs successfully
1) [Database Setup](https://github.com/roachlong/distributed-transactions-poc/wiki/03\)-Database-Setup): Then initialize your new databases using the migration scripts
1) [Change Data Capture](https://github.com/roachlong/distributed-transactions-poc/wiki/04\)-Change-Data-Capture): Next we'll setup infrastructure to support the transactional outbox pattern
1) [Load Static Data](https://github.com/roachlong/distributed-transactions-poc/wiki/05\)-Load-Static-Data): And then seed the database with data required for valuation
1) [Initialize the Workflow](https://github.com/roachlong/distributed-transactions-poc/wiki/06\)-Initialize-the-Workflow): Now we can kick-off the workflow with a process to generate rebalancing requests
1) [Build the Trade Fill Module](https://github.com/roachlong/distributed-transactions-poc/wiki/07\)-Build-the-Trade-Fill-Module): And extend the pipeline to draw down on block orders as trades are filled
1) [Create an Allocations API](https://github.com/roachlong/distributed-transactions-poc/wiki/08\)-Create-an-Allocations-API): Which we will use to serve paginated data through a web API
