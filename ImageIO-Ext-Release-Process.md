This wiki page is to describe the release process for ImageIO-Ext

1. Select the release branch for the version you want to release, e.g. 1.1.x and prepare a tag as follows
2. Edit the file rename.xml located at the root dir of the source and change the target version to match the new release versions
3. Run `ant -f rename.xml` which will rename the artifacts' version all together.
4. Commit and push the change made for the release. Then create a tag for this commit and commit again to go back to the snapshot version. At this stage, I would download the tag and work inside it.
5. Do a full build with `mvn clean install -Preleasebuild`
6. Deploy on GeoSolutions Maven repository `mvn deploy -Pdeploygeosolutions,releasebuild`
7. Deploy on OSGEO Maven repository `mvn deploy -Pdeployosgeo,releasebuild`
8. Put together the JARs to be shipped. `cd release` -> `mvn clean install -Preleasebuild` so that `release/target/dependencies`  contains all JARs to be shipped
10. Create the javadocs as a zip inside target/release with `mvn -Preleasebuild javadoc:javadoc assembly:attached -Dmaven.test.skip=true`

Notice that you will need to set up proper accounts for the various repos on which you want to upload artifacts.
