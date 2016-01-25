OpenMapKit es una aplicación móvil para Android para la edición de atributos y características en OpenStreetMap. Está diseñado para trabajar en conjunto con OpenDataKit.

## Pre-Taller

-Instala la [nuevo versión](https://github.com/AmericanRedCross/OpenMapKitAndroid/releases) de **[ODK Collect](https://play.google.com/store/apps/details?id=org.odk.collect.android) y [OpenMapKit](https://play.google.com/store/apps/details?id=org.redcross.openmapkit)** en tu dispositivo móvil.

-Sí tienes un cable USB para conectar tu dispositivo móvil de Android, por favor, traen. Nos gustaría transferir algunos  imágenes de satélite a tu dispositivo. Algo como [Android File Transfer](https://www.android.com/filetransfer/) puede ayudarte copiar datos a tu dispositivo móvil.

## Configuración

-Copie el .osm fichero de OpenStreetMap Piura en tu dispositivo móvil dentro de la carpeta de openmapkit > osm. Sí quieres aprender como el fichero de osm estaba creado, click [aquí](https://github.com/americanredcross/openmapkitandroid/wiki/OSM%20Data%20from%20the%20Overpass%20API). Para ver la consulta se utilizaba, click [aquí](https://gist.github.com/d3netxer/9873d33c28ec10739384).

<img width="498" alt="screen shot 2016-01-06 at 2 59 44 pm" src="https://cloud.githubusercontent.com/assets/2665840/12153118/2aa392c8-b486-11e5-8a06-4d788b01ffcb.png">

-Copie los imágenes de satélite y los azulejos de OSM en tu dispositivo móvil como mapas base, dentro del fichero de openmapkit > mbtiles. Sí quieres aprender como crear tu azulejos propios click [aquí](https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/Creating-Your-Own-MBTiles-Basemap-File). Para ver el cuadro delimitador usaba para Piura, click [aquí](https://gist.github.com/d3netxer/6d89c8db6e597a040ac4).

-Su credenciales de [Ona](ona.io) será enviada a ti. Las formas ya se han creado y subido a las cuentas de Ona. Sí quieres aprender como crear tus formas propios, click [aquí](https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/OpenDataKit-Forms-for-OpenMapKit). Puedes ver las formas de XLSforms que se crearon para [edificios](https://docs.google.com/spreadsheets/d/11H4-mGYTS61GLjSbVoTbmhoI5DjlF5fcBwNwQcvd2Go/edit?usp=sharing), [carreteras](https://docs.google.com/spreadsheets/d/1mHolHKp4Ws3fdmiLwh7yHAnv6Kz9WCjzXhfG24TVTOQ/edit?usp=sharing), and [puntos de interés](https://docs.google.com/spreadsheets/d/1HtKh5WxrTOyzMEdz5ss4iBfFtyug95IT5GgTL06hwAs/edit?usp=sharing).

-Abre OpenDataKit Collector en tu dispositivo móvil y ponga tus credenciales de Ona y descarga las formas de Ona:

### Configurar Servidor de Formas en ODK Collect App

Va a **parámetros**, y click en **vvv** y ajusta la URL. Para la URL, registre el nombre de tu cuenta de Ona despues de ```http://ona.io/```
E.g. ```http://ona.io/tgertin``` ahora registre su usuario y su clave.

[[ http://i.imgur.com/vCRFA38.gif | height = 600px]]

### Descarga Los Formas de Ona

En el menú principal de ODK Collect vaya a **xxx** para descargar tus formas completos del servidor de OMK.

[[ http://i.imgur.com/dnxRG5b.gif | height = 600px]]

##  Recojo de Campo Flujo de Trabajo

1. En el menú principal va a **Fill Blank Form** y seleciona el tipo de forma para usar dependiendo en el tipo de topografía relacionada que quieres agrupar o modificar (edificios, carretera, o punto de interés).

2. Rellene el formulario (ver ejemplos). Puedes continuar rellenando el formulario por deslizando el dedo a la derecha por la pantalla (deslizando adelante). Parte de este proceso es iniciando OpenMapKit de el forma. Tendrá que click encima de 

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