## Pre-Workshop

-Install the [latest release](https://github.com/AmericanRedCross/OpenMapKitAndroid/releases) of **[ODK Collect](https://play.google.com/store/apps/details?id=org.odk.collect.android) and [OpenMapKit](https://play.google.com/store/apps/details?id=org.redcross.openmapkit)** on your mobile device.

-If you have a USB cord to connect your Android mobile device to a computer please bring it. We would like to transfer some imagery files to your device. Something like [Android File Transfer](https://www.android.com/filetransfer/) can help you copy files onto your mobile device.

## Setup

-Copy OpenStreetMap Piura .osm file onto phone, inside of the openmapkit > osm folder. If you would like to learn how the osm file was created, click [here](https://github.com/americanredcross/openmapkitandroid/wiki/OSM%20Data%20from%20the%20Overpass%20API). To see the Overpass query used, click [here](https://gist.github.com/d3netxer/9873d33c28ec10739384).

<img width="498" alt="screen shot 2016-01-06 at 2 59 44 pm" src="https://cloud.githubusercontent.com/assets/2665840/12153118/2aa392c8-b486-11e5-8a06-4d788b01ffcb.png">

-Copy Satellite Imagery and OSM tiles to your phone as basemaps, inside of the openmapkit > mbtiles folder. If you would like to learn how to create your own tiles click [here](https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/Creating-Your-Own-MBTiles-Basemap-File). To see the bounding box used for Piura, click [here](https://gist.github.com/d3netxer/6d89c8db6e597a040ac4).

-Your [Ona](ona.io) credentials will be distributed to you. The forms have already been created and uploaded to the Ona accounts. If you would like to learn how to create your own forms, click [here](https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/OpenDataKit-Forms-for-OpenMapKit). You can view the XLSforms that were created for [buildings](https://docs.google.com/spreadsheets/d/11H4-mGYTS61GLjSbVoTbmhoI5DjlF5fcBwNwQcvd2Go/edit?usp=sharing), [highways](https://docs.google.com/spreadsheets/d/1mHolHKp4Ws3fdmiLwh7yHAnv6Kz9WCjzXhfG24TVTOQ/edit?usp=sharing), and [points of interest](https://docs.google.com/spreadsheets/d/1HtKh5WxrTOyzMEdz5ss4iBfFtyug95IT5GgTL06hwAs/edit?usp=sharing).

-On your Android Mobile device open OpenDataKit Collector, put in your Ona credentials and download the forms from Ona.

### Configure Form Server in ODK Collect App

[[ http://i.imgur.com/LMRFBgJ.gif | height = 600px]]

![gettingstarted](https://cloud.githubusercontent.com/assets/7816685/6696648/4a1e8fde-ccc1-11e4-92a2-800ee7e41b65.gif)

[[ https://cloud.githubusercontent.com/assets/506078/7143725/e08011e8-e295-11e4-8df4-53db84657b5c.png | height = 600px]]

Go to **settings**, then click on **Configure platform settings** and adjust the Server URL as per the below image

[[ https://cloud.githubusercontent.com/assets/506078/7143730/e0955940-e295-11e4-8152-f5128f0374f1.png  | height = 600px]]

Enter the name of your Ona account after ```http://ona.io/```
E.g. ```http://ona.io/robertbanick```

[[ https://cloud.githubusercontent.com/assets/506078/7143729/e08654d6-e295-11e4-9bca-abbb9f074a80.png | height = 600px]]

Now enter your username and password

### Download forms from Ona

On the main ODK Collect menu go to **Get Blank Form** to download your completed forms from the OMK Form Server.

## Workflow

-whatever type of feature you want to edit, you need to first select the appropriate form or else the wrong tags will show up.

-You will not see the OSM data unless you are zoomed in enough

1. Select the type of form to use depending on the type of feature you want to collect of modify (building, road, or Point of Interest)

2. Fill out form, see example

3. Save form. 

Repeat the process for each object you collect of modify in the field

After collection process: You need to submit your forms back into Ona, you can wait until you have an internet connection to do this. After your forms are in Ona you can download them into your computer (need directions). 

Directions on how to import into JOSM, merge the OSM files. Then need instructions on JOSM.