## building dcc-download

_on dcc-portal-blue_

Setup dcc-download
* clone https://github.com/ohsu-comp-bio/dcc-download.git to ~
* Built the server using the installed mvn command, following these [directions](https://github.com/ohsu-comp-bio/dcc-download/tree/develop/dcc-download-server#building)
* cd to /opt/server 
* cp ~/dcc-download/dcc-download-server/target/dcc-download-server-4.3.12-SNAPSHOT-dist.tar.gz .
* tar -xvf dcc-download-server-4.3.12-SNAPSHOT-dist.tar.gz
* adjust /opt/server/conf/application.yml based on data directories from [dcc-release](https://github.com/ohsu-comp-bio/dcc-download/wiki/preparing-data-from-dcc-release) 
* start via bin/dcc-download-server start

Inform dcc-portal about dcc-download in it's conf/application.yml

The serverUrl is the url where the dcc-portal-server can communicate with dcc-download
The publicServerUrl is the url where the *client* can communicate with dcc-download
The secret and key are used to encrypt the token used for the download.

```
# Data download
download:
  enabled: true
  serverUrl: "http://localhost:9092"
  publicServerUrl: "https://dms-staging.compbio.ohsu.edu/downloads"
  sharedSecret: "xxxx"
  aesKey: "yyy"
```


