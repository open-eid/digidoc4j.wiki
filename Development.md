# How to start DigiDoc4j development

Since release 1.0.6 the building system for DigiDoc4j is [Maven](http://maven.apache.org/).

```bash
git clone https://github.com/open-eid/digidoc4j.git

cd digidoc4j
./mvnw clean package
```

API is available via [JavaDoc](http://open-eid.github.io/digidoc4j/).

To run tests:

```bash
./mvnw test
```

### To build and run tests inside IDEA

There are no special concerns for building and running tests under IDEA when using Maven.

Finally setup CheckStyle rules like so:

1. Open __CheckStyle tool window__ 
2. Change rules to: __RIA__ (define and activate ruleset with `checkstyle.xml`)
3. Now press run and check that CheckStyle did not find any problems

# Releasing in GitHub
1. Update the [release notes](https://github.com/open-eid/digidoc4j/blob/master/RELEASE-NOTES.txt)
2. Update the `project.version` number in the [pom.xml](https://github.com/open-eid/digidoc4j/blob/master/pom.xml) file
3. Add a tag to the last commit (`public-*`) you want to release
4. Make sure your `JAVA_HOME` environment variable points to **Java 8 JDK** installation
5. Run `./mvnw clean package` to build the artifacts to the `target` directory
6. Push the changes
7. [Draft a new release in GitHub](https://github.com/open-eid/digidoc4j/releases)
8. Choose the correct tag for the release, write something useful and upload the built artifacts as assets of the current release
9. Publish the release

## Publishing Javadoc to GitHub Pages
Javadoc for DigiDoc4j is available in [GitHub Pages](https://open-eid.github.io/digidoc4j/). In order to update it, follow these instructions:
1. Make sure your `JAVA_HOME` environment variable points to **the latest Java LTS JDK** installation (currently Java 21). As each Java version
   generates a bit different Javadoc, we don't want any unnecessary "version hopping", which would introduce excessive changes. Java 8 and
   older versions would generate broken Javadoc for this project. 
2. In DigiDoc4j's Git root directory, run the following commands to update Javadoc in `gh-pages` branch:
   ```bash
   git checkout master
   # Build the project and documentation
   ./mvnw clean package -Dgpg.skip -DskipTests
   git checkout gh-pages
   # Back up the generated Javadoc before emptying the directory (destination does not matter
   # - just make sure to use the same directory for restoring the backup later)
   mv digidoc4j/target/reports/apidocs ../
   # Delete all the files and directories from Git repository except the hidden ones
   rm -rf *
   # Restore the previously backed up Javadoc
   mv ../apidocs/* ./
   rmdir ../apidocs
   ```
3. Check Git diff to ensure the modifications are correct
4. Create a new Git feature branch, commit the modifications and create a pull request into `gh-pages` branch

# Releasing in Maven Central Repository
1. Make sure that you have an account for [Maven Central Portal](https://central.sonatype.com/) (the same account that
   was previously used for Sonatype OSS Repository Hosting) and you have rights to publish to **org.digidoc4j** namespace.
   * If you do not have an account, follow the instructions in
     [Central Portal registration documentation](https://central.sonatype.org/register/central-portal/)
   * If you do not have publishing rights to **org.digidoc4j** namespace, ask a registered publisher to send a support
     ticket to [Central Support](mailto:central-support@sonatype.com) to add your username to the namespace.
     - The username must be already registered by following the instructions on the registration page.
     - The email account that submits the support request must be a registered publisher on the namespace in question.
2. Make sure that you have [GPG installed and keys generated](https://central.sonatype.org/publish/requirements/gpg/)
3. Make sure that [your public key is published](https://futureboy.us/pgp.html#Publishing) in [MIT PGP Public Key Server](http://pgp.mit.edu:11371/) (it is one option)
4. For deployment there are two possibilities:
   * [Create and upload release bundle](https://central.sonatype.org/publish/publish-portal-upload/) OR
   * Make sure your `JAVA_HOME` environment variable points to **Java 8 JDK** installation and run
     `./mvnw clean deploy -P delivery` with your [central publishing token credentials](https://central.sonatype.org/publish/generate-portal-token/)
     and GPG profile defined in your `.m2/settings.xml` file; for example:
```xml
<settings>
  <servers>
    <server>
      <id>central</id>
      <username><!-- your token username --></username>
      <password><!-- your token password --></password>
    </server>
  </servers>
  <profiles>
    <profile>
      <id>central</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.executable><!-- /path/to/gpg --></gpg.executable>
        <gpg.passphrase><!-- your signing key passphrase --></gpg.passphrase>
      </properties>
    </profile>
  </profiles>
</settings>
```
