This wiki page is to describe the release process for ImageIO-Ext

1. Select the release branch for the version you want to release, e.g. 1.1.x and prepare a tag as follows
2. Edit the file rename.xml located at the root dir of the source and change the target version to match the new release versions
3. Run `ant -f rename.xml` which will rename the artifacts' version all together.
4. Commit and push the change made for the release. 
5. Then create a tag for this commit:
`git tag A.B.C -a -m "Tagging A.B.C release"`
as an instance: 
`git tag 1.1.6 -a -m "Tagging 1.1.6 release"`
and finally push the tag.
`git push --tags`
7. edit again the rename.xml to go back to the SNAPSHOT version, run the ant task and commit the changes as done in steps 3, 4.
8. At this stage, I would download the tag and work inside it.
9. Do a full build with `mvn clean install -Preleasebuild`
10. Deploy on GeoSolutions Maven repository `mvn deploy -Pdeploygeosolutions,releasebuild`
11. Deploy on OSGEO Maven repository `mvn deploy -Pdeployosgeo,releasebuild`
12. Put together the JARs to be shipped. `cd release` -> `mvn clean install -Preleasebuild` so that `release/target/dependencies`  contains all JARs to be shipped
13. Create the javadocs as a zip inside target/release with `mvn -Preleasebuild javadoc:javadoc assembly:attached -Dmaven.test.skip=true`

Notice that you will need to set up proper accounts for the various repos on which you want to upload artifacts.
