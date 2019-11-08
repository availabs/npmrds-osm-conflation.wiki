# The Twelve-Factor App

## II. Dependencies

> **A twelve-factor app never relies on implicit existence of system-wide packages**

> Twelve-factor apps also do not rely on the implicit existence of any system tools. Examples include shelling out to ImageMagick or curl. While these tools may exist on many or even most systems, there is no guarantee that they will exist on all systems where the app may run in the future, or whether the version found on a future system will be compatible with the app. If the app needs to shell out to a system tool, that tool should be vendored into the app.

This project depends heavily upon system tools, namely:

* [jq](https://stedolan.github.io/jq/)
* [GDAL](https://gdal.org/)
* [Osmosis](https://wiki.openstreetmap.org/wiki/Osmosis)

Future work could include downloading these currently system-wide dependencies
into a project local directory. We could then alter the PATH for all project scripts
to include that dir.
  
### Binary downloads:

* [jq](https://stedolan.github.io/jq/download/)
* [osmosis](https://wiki.openstreetmap.org/wiki/Osmosis#Downloading)

### gdal (ogr2ogr)

Getting the binaries for ogr2ogr does not look easy:

* [download documentation page](https://gdal.org/download.html)
* [debian gdal dist](https://tracker.debian.org/pkg/gdal)
    
## Outside links within _The Twelve-Factor App_ pages

* [Applying the Unix Process Model to Web Apps](https://adam.herokuapp.com/past/2011/5/9/applying_the_unix_process_model_to_web_apps/)
