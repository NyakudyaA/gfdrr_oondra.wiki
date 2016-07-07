# Introduction

Data that is to be loaded in geonode can be downloaded in various forms and from various source. [World Pop](http://www.worldpop.org.uk/) provides population data which can be utilised in geonode.

## Downloading data

The data from the world pop site can be downloaded using a script/manually and the data comes in raster format. Once the data has been downloaded it needs to be ingested in geonode. The geonode uses geoserver and postgres as backend and the data can be ingested using geoserver rest api.

## Geoserver
Download the data into a preferred folder and rename the raster layers to be have names which are consistent (we need a naming convention for the raster layers generated).

Using the geoserver  [REST API](http://docs.geoserver.org/stable/en/user/rest/api/) we can then ingest the layers into geoserver. 

* Create a geoserver workspace which can be used to store all the world population data.

  `curl -v -u username:password  -XPOST -H "Content-type: text/xml" -d "<workspace><name>geonode</name></workspace>"
  http://localhost:8080/geoserver/rest/workspaces`
 

* Create a geotiff coverage store
  All coverage store should be representative for the country in which we ingesting data for. The coverage can either 
  be the country name or the iso code.

  `curl -u username:password -v -XPOST -H 'Content-Type: application/xml' -d '<coverageStore><name>name_of_coverage</name><workspace>geonode</workspace> <enabled>true</enabled><type>GeoTIFF</type></coverageStore>' http://127.0.0.1:8080/geoserver/rest/workspaces/geonode/coveragestores`

* Upload the downloaded world population file into geoserver.
  `upload the file into coverage store

    `curl -u username:password -v -XPUT -H 'Content-type: text/plain' -d 'file:/geonode/geoserver/data/data/geonode/eritrea/ERI10v3.tif' http://127.0.0.1:8080/geoserver/rest/workspaces/geonode/coveragestores/name_of_coverage/external.geotiff?configure=first\&coverageName=name_of_layer_to_be_shown`

The raster layer becomes visible in geonode.

## Downloading Population data using API
Following work that was already done by Samweli there exists an API in which you can download population data. The API documentation and source code can be viewed at [World Pop Api](https://github.com/codeforresilience/worldpop-api)

The API utilised can also be used to download population data in QGIS under inasafe.

If you are using a clone of inasafe then you can add a remote of Samweli inasafe branch and checkout his world pop download tree.

*  Clone the inasafe git repo in qgis plugins directory by doing: `git clone git@github.com:Samweli/inasafe.git` and then `git checkout worldpop_integration`

* Open Qgis and activate the inasafe plugin

![Population Downloader Icon](https://s32.postimg.org/x6ny5wynp/pop.png)

* A new icon appears on inasafe which allows downloading population data. 

 ![Population downloader](https://s31.postimg.org/kgjlsmrp7/pop_d.png)
 

  


