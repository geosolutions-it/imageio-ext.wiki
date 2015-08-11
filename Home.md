# The ImageIO-Ext Project
![GeoSolutions Rocks!](http://3.bp.blogspot.com/_0_xIiXP5xuY/TUGnIbDpcgI/AAAAAAAAAOY/gKhkBdKZcfs/s1600/imageio_jpg_580x320_crop_q85.jpg)

The **ImageIO-Ext** is an Open Source project that provides extensions, fixes and improvements for the standard Oracle Java Image I/O project such as:

1. Support for the [GDAL](http://www.gdal.org/) I/O library
2. Support for reading/writing JPEG2000 files with [Kakadu](http://www.kakadusoftware.com/)
3. Improved support for reading/writing tiff files 
4. A Reader/Writer for JPEG images based on the [libjpeg-turbo](http://libjpeg-turbo.virtualgl.org/) open source high performance library. More info can be found [here](https://github.com/geosolutions-it/imageio-ext/wiki/TurboJPEG-plugin)
5. A NITF plugin based on [NITRO](http://nitro-nitf.sourceforge.net/wikka.php?wakka=HomePage). More info can be found [here](https://github.com/geosolutions-it/imageio-ext/wiki/NITF-plugin)
6. A new PNG Writer with improved performances. More informations can be found [here](https://github.com/geosolutions-it/imageio-ext/wiki/PNG-plugin).

The ImageIO library provides support for encoding/decoding raster formats in Java. Some useful documentation on ImageIO can be found [here](http://docs.oracle.com/javase/1.4.2/docs/guide/imageio/spec/imageio_guideTOC.fm.html).

See the documentation below for more information on the ImageIO-Ext project.

# Releases and Downloads
Current stable release is **[1.1.12](http://demo.geo-solutions.it/share/github/imageio-ext/releases/1.1.X/1.1.12/)**. Check [this page](https://github.com/geosolutions-it/imageio-ext/wiki/Releases) for additional information on how to download artifacts and binaries.

# Mailing Lists
Mailing Lists are currently hosted on the old java.net infrastructure [here](http://java.net/projects/imageio-ext/lists).

# Working with ImageIO-Ext
Here below you can find links with useful information for working with ImageIO-Ext.

* [Documentation](https://github.com/geosolutions-it/imageio-ext/wiki/Documentation)
* [Releases](https://github.com/geosolutions-it/imageio-ext/wiki/Releases)
* [Working with Maven](https://github.com/geosolutions-it/imageio-ext/wiki/Working-with-Maven)
* [Continuos Build] (https://github.com/geosolutions-it/imageio-ext/wiki/ContinuosIntegration)

# Important Notice
**In case you want to enable ECW Decode support, it is mandatory you agree with the ECW Eula. Moreover if you want to support ECW Decode in a Server application you need to BUY a license from ERDAS.**

# License
**ImageIO-Ext** is released partly under [LGPL](https://github.com/geosolutions-it/imageio-ext/blob/master/LICENSE.txt) license partly under the [BSD](https://github.com/geosolutions-it/imageio-ext/blob/master/plugin/tiff/LICENSE.txt) license (namely, derivative work from imageio source code). Refer to the code tree for more information.