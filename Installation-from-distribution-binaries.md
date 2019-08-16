This section details installation and configuration GHOSTS from pre-compiled binaries for both the server and client.

### Server
Easy installation requires [Docker](https://docs.docker.com/install/) and [Docker Compose](https://docs.docker.com/compose/install/). Using [this docker-compose.yml file](https://github.com/cmu-sei/GHOSTS/blob/master/Ghosts.Api/docker-compose.yml), the required containers will be downloaded and configured automatically. The command to stand up the GHOSTS containers is simply (in the directory where you placed the docker-compose file:

$ `docker-compose up -d`

Once the command completes, if you open [http://localhost:5000/api/home](http://localhost:5000/api/home) in your browser, you should see the initial API page outlining the version of the install, and a few test machine entries. If this page renders, your API is up, running and available.

### Client

Click [here to download the current client zip file](https://cmu.box.com/s/yciqakkc7vq2g62emuvnt7k3hx6bgqh0). Unzip to your client machine in a directory such as `c:\exercise\ghosts`. You will need to adjust configuration in ./config/application.json in order for your client to talk to your previously installed API server above.
