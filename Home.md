![ImageIO-Ext](http://2.bp.blogspot.com/-PSUhxcqe02o/TUGnIbDpcgI/AAAAAAAAAOY/MfI-mEpvQHA/s1600/imageio_jpg_580x320_crop_q85.jpg)

The **ImageIO-Ext** is an Open Source project that provides extensions, fixes and improvements for the standard Oracle Java Image I/O project such as:

1. Support the [GDAL](http://www.gdal.org/) I/O library
2. Support for readeing/writing JPEG2000 files with Kakadu
3. Improved support for reading/writing tiff files 
4. A Reader/Writer for JPEG images based on the [libjpeg-turbo](http://libjpeg-turbo.virtualgl.org/) open source high performance library
5. A NITF plugin based on [NITRO](http://nitro-nitf.sourceforge.net/wikka.php?wakka=HomePage). More info can be found [here](NITF-plugin)

# Mailing Lists
Mailing Lists are currently still hosted on the old java.net infrastructure [here](http://java.net/projects/imageio-ext/lists).

# Documentation
* [Milestone Creation Process](ImageIO-Ext-Milestone-Creation-Process)
* [Release Process](https://github.com/geosolutions-it/imageio-ext/wiki/ImageIO-Ext-Release-Process)
* [Snapshot Deployment](ImageIO-Ext-Snapshot-Deployment)
* [NITF plugin](NITF-plugin)
* [TIFF plugin](TIFF-plugin)
* [TurboJPEG plugin](TurboJPEG-plugin)

# Releases
## Current Stable
Current stable release is **1.1.6**. Artifacts can be found [here](http://demo.geo-solutions.it/share/github/imageio-ext/releases/1.1.X/1.1.6/), specifically:

1.  [Jars](http://demo.geo-solutions.it/share/github/imageio-ext/releases/1.1.X/1.1.6/imageio-ext-1.1.6-jars.zip)
2.  [JavaDocs](http://demo.geo-solutions.it/share/github/imageio-ext/releases/1.1.X/1.1.6/imageio-ext-1.1.6-javadocs.zip)
3.  [Sources](http://demo.geo-solutions.it/share/github/imageio-ext/releases/1.1.X/1.1.6/imageio-ext-1.1.6-sources.zip)
4.  [NetCDF Libs](http://demo.geo-solutions.it/share/github/imageio-ext/releases/1.1.X/1.1.6/imageio-ext-1.1.6-netcdf.zip)

## Older releases
Older releases are hosted on the Java.net infrastructure. Please check the old website [here](http://java.net/projects/imageio-ext/downloads/directory/Releases).

# Working with Maven
All the deployed imageio-ext maven artifacts are available [here](http://maven.geo-solutions.it/it/geosolutions/imageio-ext/).

# Important Notice
In case you want to enable ECW Decode support, it is mandatory you agree with the ECW Eula. Moreover if you want to support ECW Decode in a Server application you need to BUY a license from ERDAS.

# License
**ImageIO-Ext** is released partly under [LGPL](https://github.com/geosolutions-it/imageio-ext/blob/master/LICENSE.txt) license partly under the [BSD](https://github.com/geosolutions-it/imageio-ext/blob/master/plugin/tiff/LICENSE.txt) license (namely, derivative work from imageio source code). Refer to the code tree for more information.