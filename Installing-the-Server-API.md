Installation should be done in the following order for simplicity:

1. Postgres database 
2. API 
3. App or Grafana (recommended)
4. Client(s) - verify one, then deploy the remainder

You will need at least one "in-exercise" url that clients can reach. We classify these type of endpoints as out of game in our ROE, and liken them to telemetry data that a product like Microsoft Office might use to inform the parent company with metadata about its product use.

https://api.ghosts.app 
we might use a url like this for clients to route to the API – Clients will use to report their status and get responses back from here

[OPTIONAL - replace with Grafana]
https://admin.ghosts.app 
for the admin server showing reports (and more in the future) - you'll be able to hit this in a browser and watch the system status over time 

If you use https, you'll likely need certificates for these urls, although GHOSTS tries to ignore certs if possible.

## Network

Any in-game traffic on ports 80 and/or 443 must be allowed to the control server from the clients. Similar considerations may need to be made when using vtunnel, though this is only in cases where the firewall's default setup is extremely restrictive.

## Docker-Based Setup

Note: The following section is for building the code and containers from scratch and you will have had to have built the project first in order to then build the container. **If you simply want to deploy the necessary docker containers to run the API, skip to the [Installation from binaries page](https://github.com/cmu-sei/GHOSTS/wiki/Installation-from-distribution-binaries).**

Containers are by far the easiest manner to manage and deploy the GHOSTS platform, and a simple dockerfile and compose file are included to get the system up and running quickly.

Build the docker image for GHOSTS API via: 

`$ docker build . -t ghosts/api --no-cache -f dockerfile-api`
Then stand up the entire stack via:

`$ docker-compose -f compose-api.yml up`
Pointing a browser at localhost/api/home – the stack should start normally.

## "From scratch" Setup (typically done on a single VM)

### Postgres
A standard version 10.1 or newer Postgres database will be needed by the API to store information passed back and forth between the C2 server and the clients under its control. Once you have Postgres setup, we need to create a user that the API will use to connect. This user will need the ability to create and modify tables in the application database, typically named "ghosts". 
Setup Postgres

```$ psql -U postgres
psql> create user ghosts with password 'scotty@1' ;
psql> create database ghosts owner ghosts;
psql> \c ghosts
```

We now have an empty ghosts database. On first launch, the API will automatically create the tables necessary for the system to run. 

Note: You may have to adjust user authentication via `pg_hba.conf`. See more [here](https://stackoverflow.com/questions/18664074/getting-error-peer-authentication-failed-for-user-postgres-when-trying-to-ge#18664239).

### API
The only setting that we will be required to change for a new installation is our database connection string within appsettings.json.

The API is dotnet core. This is best served via nginx proxy. More information can be found [here](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?tabs=aspnetcore2x).

The command to run the application is

`$ dotnet ghosts.api.dll`

The API automatically creates a default username | password admin account as:

scottie@cert.org | scotty@1

### App
Simple configuration of the app is still under construction, you'll need to search/grep the distribution directory for `http://localhost:59460/api` and replace this with your API url.

The admin app is built on the latest angular 5, so we'll need Node and npm in order to easily install:

Node can be installed from [here](https://nodejs.org/en/download/).
Instructions on installing npm can be found [here](https://www.npmjs.com/get-npm).
Once these are installed, we can use npm to install all of the packages needed by the GHOSTS app via a npm install in your install directory - https://docs.npmjs.com/cli/install
To serve the site, the command is `ng serve` - https://angular.io/guide/deployment

### Reporting

Grafana is the recommended way to view API data.