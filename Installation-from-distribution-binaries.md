This section details the installation and configuration of GHOSTS from precompiled binaries for both the server and client.

### We are currently on v4/5 of the server API and client. Hopefully, this makes things more streamlined to get up and running quickly. V4 is not backward compatible with previous versions.

[V6](https://github.com/cmu-sei/GHOSTS/wiki/6.0.0-BETA-RELEASE-Notes) is coming soon. V6 is backward compatible with V4, but adds significant improvements and new capabilities.

### Server
Easy installation requires [Docker](https://docs.docker.com/install/) and [Docker Compose](https://docs.docker.com/compose/install/). Using [this docker-compose.yml file](https://github.com/cmu-sei/GHOSTS/blob/master/src/Ghosts.Api/docker-compose.yml), the required containers will be downloaded and configured automatically. The command to stand up the GHOSTS containers is simply (in the directory where you placed the docker-compose file:

$ `docker-compose up -d`

Once the command completes, if you open [http://localhost:5000/api/home](http://localhost:5000/api/home) in your browser, you should see the initial API page outlining the version of the install, and a few test machine entries. If this page renders, your API is up, running, and available.

You will still need to set up Grafana as outlined [here](https://github.com/cmu-sei/GHOSTS/wiki/Configuring-Grafana-Reporting). Beware that you must often `chown` the host location of the container as listed in the docker-compose file or the container will just continually restart in error due to insufficient permissions.

For those installing on bare metal, the latest zip of the API [is here](https://cmu.box.com/s/gz62rltw8ajkhomt3c2kvbtpw56yikd1). You'll need version 6.0 of the dotnet framework runtime [from here](https://dotnet.microsoft.com/download).

### Client

For any of the clients utilizing the browser, an automation driver is necessary to be included into the same folder as the GHOSTS binary. For Firefox, [download the appropriate Geckodriver for your version of the browser here](https://github.com/mozilla/geckodriver/releases). For Chrome, [download the appropriate Chromedriver for your version of the browser here](https://chromedriver.chromium.org/downloads).

#### Windows Client
Your client Windows machine will need to have at least [Microsoft DotNet 4.7.x runtime installed](https://dotnet.microsoft.com/download/dotnet-framework/net47). Again, note that you only need the runtime, not the full SDK.

If you are running Office x64, [you will need to use this client most likely, especially for Outlook](https://cmu.box.com/s/3vpo16sbm8dg52p4tn129h0l6rjj9iuz) as there are some fall-back problems in referenced libraries.

Otherwise, [download the current 32-bit client zip file v4.0](https://cmu.box.com/s/k6uecc7p6d6q3ue48vxg2kp3qv76njpk).

Note that Office 365 x64 falls back to 32-bit under the hood, so the latter client seems to work fine for those installations.

Unzip to your client machine in a directory such as `c:\exercise\ghosts`. You will need to adjust configuration in ./config/application.json in order for your client to talk to your previously installed API server above.

#### Linux Client
Your client Linux machine will need to have the latest [Microsoft dotnetcore runtime](https://dotnet.microsoft.com/download) installed (Note that for the GHOSTS client, there are versions for dotnercoreapp3.1 - this will eventually go away — and dotnet6.0, which is LTS and should stick around for a while). Again, note that you only need the runtime installed, not the full SDK.

Click [here to download the current Linux client (v3.0)](https://cmu.box.com/s/1696ptcmdsu36f0qicx100kkesf4t3gv) or the [Previous v2.6](https://cmu.box.com/s/mjwp5ku5jpv0xhiui8xxqsdvsdjzbj0x) zip file. Unzip to a folder such as ~/ghosts for the user that you want GHOSTS to run as.

Note that on Linux machines running the client as root and utilizing web browsing may result in failures due to Gecko/Chromedriver issues with displays. The GHOSTS client should typically be run as a user, and not as root.