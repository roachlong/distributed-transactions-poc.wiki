## Clone the Repository
First install [git](https://git-scm.com) if you don't already have it.  Instructions for Mac, Windows or Linux can be found [here](https://www.atlassian.com/git/tutorials/install-git).  Then open a Mac Terminal or Windows PowerShell in your workspace folder (or wherever you keep your local repositories) and execute the following command.
```
git clone https://github.com/roachlong/distributed-transactions-poc.git
cd distributed-transactions-poc
git status
```

## .Net Framework
First download and install the .Net 8.0 SDK on [Mac](https://download.visualstudio.microsoft.com/download/pr/35b0fb29-cadc-4083-aa26-6cecd2e7ffa1/1a9972a435b73ffdd0b462f979ea5b23/dotnet-sdk-8.0.403-osx-arm64.pkg) or [Windows]([x64](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-8.0.404-windows-x64-installer)

## Visual Studio Code
Not required, but recommended and very easy to use.  On Mac you can install with ```brew install --cask visual-studio-code``` or you can download for your appropriate platform from [here](https://code.visualstudio.com/download).  Then launch VS Code and open Extensions from the left hand toolbar to make sure you have the following extensions installed:
* YAML Language Support by Red Hat
* C# Dev Key Official C# extension from Microsoft

Then from the VS Code Explorer tab click Open Folder and navigate to your local distributed-transactions-poc repository location and select the folder.

## Docker
For Mac you can use brew, but if you're on Mac Silicone you may need additional virtualization software such as colima.
```
brew install colima
brew install docker
docker --version
colima start
colima status
brew install docker-compose
```
For Windows you can install Docker Desktop and follow the instructions outlined [here](https://www.geeksforgeeks.org/how-to-install-docker-on-windows/).

## Kafka
For the PoC we'll run Kafka in Docker but we may want to use the client tools to set things up.  On Mac we can install Kafka with ```brew install kafka``` and on Windows we can download and extract the tar file from [here](https://kafka.apache.org/downloads), then add the location of the Kafka .bat files (i.e. C:\Users\myname\kafka\bin\Windows) to your Windows Path environment variable.

## Cockroach
If we're executing the PoC as a stand alone lab we can install and run a single node instance of cockroach on our laptops.  For Mac you can install CRDB with ```brew install cockroachdb/tap/cockroach```.  For Windows you can download and extract the latest binary from [here](https://www.cockroachlabs.com/docs/releases), then add the location of the cockroach.exe file (i.e. C:\Users\myname\AppData\Roaming\cockroach) to your Windows Path environment variable.

Then open a new Mac Terminal or PowerShell window and execute the following command to launch your single node database.
```
cockroach start-single-node --insecure --store=./data
```
Then open a browser to http://localhost:8080 to view the dashboard for your local cockroach instance

## Python
On Mac we can install Python with ```brew install python``` and on Windows you can follow the instructions [here](https://www.geeksforgeeks.org/how-to-install-python-on-windows) to download and run the installer.

Then we need to make sure the following packages are installed, which you may want to run in a python virtual environment.
```
python3 -m venv venv
venv/bin/pip3 install faker
venv/bin/pip3 install numpy
venv/bin/pip3 install psycopg
```

## dbworkload
This is a tool we use to simulate data flowing into cockroach, developed by one of our colleagues with python.  We can install the tool with ```pip3 install "dbworkload[postgres]"```, and then add it to your path.  On Mac or Linux with Bash you can use:
```
echo -e '\nexport PATH=`python3 -m site --user-base`/bin:$PATH' >> ~/.bashrc 
source ~/.bashrc
```
For Windows you can add the location of the dbworkload.exe file (i.e. C:\Users\myname\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.9_abcdefghijk99\LocalCache\local-packages\Python39\Scripts) to your Windows Path environment variable.  The pip command above should provide the exact path to your local python executables.