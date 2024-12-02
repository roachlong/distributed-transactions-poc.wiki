We just need to make sure the required packages are installed in Visual Studio Code.  Open up the terminal window ``` Ctrl+` ``` and follow the steps outlined below.

## Data Project
```
cd DistributedTransactions.Data/
sudo dotnet add package Microsoft.EntityFrameworkCore
sudo dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL