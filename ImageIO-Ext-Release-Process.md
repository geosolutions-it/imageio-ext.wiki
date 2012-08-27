This wiki page is to describe the release process for ImageIO-Ext

1. select the release branch for the version you want to release, e.g. 1.1.x
2. edit the file rename.xml located at the root dir of the source and change the target version to match the new release versions
3. run `ant -f rename.xml`
4. commit and push the change made for the release. We will then create a tag for this commit and commit again to go back to the snapshot version
5. Do a full build with `mvn clean install -Preleasebuild`
6. Deploy on GeoSolutions Maven repository `mvn deploy -Pdeploygeosolutions,releasebuild`
7. Deploy on OSGEO Maven repository `mvn deploy -Pdeployosgeo,releasebuild`
8. cd release -> mvn clean install -Preleasebuild so that release/target/dependencies  contains all JARs to be shipped
10. mvn -Prelease javadoc:javadoc assembly:attached -Dmaven.test.skip=true This one creates the javadocs as a zip inside target/release

Notice that you will need to set up proper accounts for the various repos on which you want to upload artifacts.

