# Library improvement proposals
Here is the list of improvements that have been proposed to make the library and the API easier to use.

#### Maven support
The problem: [Dependency Hell](https://en.wikipedia.org/wiki/Dependency_hell).
DigiDoc4j should support Maven packaging management so it would be easy for the library users and integrators to manage Java dependencies that DigiDoc4j shares.
- Maven is de facto standard how dependencies are managed in Java ecosystem no mater what build tool is used (e.g. Ant, Maven, Gradle etc). Dependencies can be published privately to Artifactory, Nexus etc. or publicly to Maven Central.
- Clear overview of transitive dependencies (dependency tree)
- Right now all the dependencies are included in a Zip file. This can cause conflicts between a library versions and requires manual work to manage those dependencies.
- Right now Ivy downloads all the dependencies every time a build is started. This makes the build process very slow and causes network overhead.
- European DSS library is using Maven as well.
- Maven enforces a clean & clear project structure (e.g. `src/main/java`, `src/test/resources` directory structure)
- The alternative would be using Gradle with both Maven and Ant benefits.

#### Replace container.getDataFile(int index) with container.getDataFile(String filePath)
- Index of a data file does not have any meaning. This is implementation details how data files are stored.
- File names are much better way of accessing files without knowing about underlying implementation details.
- BDoc uses Map to store files and indices don't have any meaning
- Use `getDataFiles()` to iterate through all the data files

#### container.getSignature(int index) and removeSignature(int id)
- Use reference string instead of index
- Same arguments as with `getDataFile(int index)`
- Signature reference would be much better parameter to use. Signature reference could be for example `S0` or `id-d41d8cd98f00b2` which are string values