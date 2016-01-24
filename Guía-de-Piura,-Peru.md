OpenMapKit es una aplicación móvil para Android para la edición de atributos y características en OpenStreetMap. Está diseñado para trabajar en conjunto con OpenDataKit.

## Pre-Taller

-Instala la [nuevo versión](https://github.com/AmericanRedCross/OpenMapKitAndroid/releases) de **[ODK Collect](https://play.google.com/store/apps/details?id=org.odk.collect.android) y [OpenMapKit](https://play.google.com/store/apps/details?id=org.redcross.openmapkit)** en tu dispositivo móvil.

-Si tienes un cable USB para conectar tu dispositivo móvil de Android, por favor, traen. Algo como [Android File Transfer](https://www.android.com/filetransfer/) puede ayudar copiar datos a tu dispositivo móvil.

-If you have a USB cord to connect your Android mobile device to a computer please bring it. We would like to transfer some imagery files to your device. Something like [Android File Transfer](https://www.android.com/filetransfer/) can help you copy files onto your mobile device.

## Setup

-Copy the OpenStreetMap Piura .osm file onto your phone inside of the openmapkit > osm folder. If you would like to learn how the osm file was created, click [here](https://github.com/americanredcross/openmapkitandroid/wiki/OSM%20Data%20from%20the%20Overpass%20API). To see the Overpass query used, click [here](https://gist.github.com/d3netxer/9873d33c28ec10739384).

<img width="498" alt="screen shot 2016-01-06 at 2 59 44 pm" src="https://cloud.githubusercontent.com/assets/2665840/12153118/2aa392c8-b486-11e5-8a06-4d788b01ffcb.png">

-Copy Satellite Imagery and OSM tiles to your phone as basemaps, inside of the openmapkit > mbtiles folder. If you would like to learn how to create your own tiles click [here](https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/Creating-Your-Own-MBTiles-Basemap-File). To see the bounding box used for Piura, click [here](https://gist.github.com/d3netxer/6d89c8db6e597a040ac4).

-Your [Ona](ona.io) credentials will be distributed to you. The forms have already been created and uploaded to the Ona accounts. If you would like to learn how to create your own forms, click [here](https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/OpenDataKit-Forms-for-OpenMapKit). You can view the XLSforms that were created for [buildings](https://docs.google.com/spreadsheets/d/11H4-mGYTS61GLjSbVoTbmhoI5DjlF5fcBwNwQcvd2Go/edit?usp=sharing), [highways](https://docs.google.com/spreadsheets/d/1mHolHKp4Ws3fdmiLwh7yHAnv6Kz9WCjzXhfG24TVTOQ/edit?usp=sharing), and [points of interest](https://docs.google.com/spreadsheets/d/1HtKh5WxrTOyzMEdz5ss4iBfFtyug95IT5GgTL06hwAs/edit?usp=sharing).

-On your Android Mobile device open OpenDataKit Collector, put in your Ona credentials and download the forms from Ona:

### Configure Form Server in ODK Collect App

Go to **settings**, then click on **Configure platform settings** and adjust the URL. For the URL, enter the name of your Ona account after ```http://ona.io/```
E.g. ```http://ona.io/tgertin``` Now enter your username and password

[[ http://i.imgur.com/vCRFA38.gif | height = 600px]]

### Download forms from Ona

On the main ODK Collect menu go to **Get Blank Form** to download your completed forms from the OMK Form Server.

[[ http://i.imgur.com/dnxRG5b.gif | height = 600px]]

## Field Collection Workflow

1. On the main ODK Collect menu go to **Fill Blank Form** and select the type of form to use depending on the type of feature you want to collect or modify (building, road, or point of interest).

2. Fill out the form (see examples). You continue filling out the form by swiping to the right (swiping forward). Part of this process is launching OpenMapKit from the form. In OpenMapKit you will either click on an existing feature or drop a new pin. You will then be able to edit any of the tags for the feature type. 

3. When you are done with the tagging in OpenMapKit you will confirm and save the tag edits to ODK Collect and it will take you back to finalizing and saving the form in ODK Collect. 

Repeat this process for each object you collect or modify in the field.

#### Collecting a building example

[[http://i.imgur.com/ifirsGa.gif]]

#### Collecting a highway example

[[http://i.imgur.com/UkfRb1J.gif]]

#### Collecting a point of interest example (water tower)

[[http://i.imgur.com/NMDb6GY.gif]]

### Tips

- You need to first select the appropriate form for the type of feature you want to edit, or else the wrong tags will show up.

- You will not see the OSM data unless you are zoomed in far enough.

## Import: Post Field Collection

After field collection you need to submit your forms back into Ona once you have an active internet connection. 

[[http://i.imgur.com/Mrwlkma.gif]]

After your forms are in Ona you can download them onto your computer. Log into ona.io, and for each type of form download a Zip folder of media attachments. 

Open the JOSM OpenStreetMap Editor. Open the multiple OSM files (File > Open). Merge the OSM files (In the Layers window, select all of the OSM files, right-click and select merge). Now you can evaluate the features you collected from the field with the existing OpenStreetMap data and upload the new data into OpenStreetMap!