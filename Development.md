# How to start digidoc4j development

```bash
git clone https://github.com/open-eid/digidoc4j.git

cd digidoc4j
ant
```

User stories are described in 
[Pivotal tracker](https://www.pivotaltracker.com/s/projects/1110130)

To load libraries (including new and updated libraries) without 
performing a complete build: ant load.dependencies

API is available via [JavaDoc](http://open-eid.github.io/digidoc4j/)

To run tests:

```bash
ant tests
```

### To build and run tests inside IDEA

When using IDEA You only need to install IvyIDEA plugin.

Steps to install IvyIDEA plugin:

1. Preferences -> Plugins
2. Click Browse repositories
3. Search for IvyIDEA
4. Click green Install Plugin button 
5. Repeat steps 3 and 4 to install CheckStyle-IDEA plugin
6. Restart IDEA

Now You need to update Ivy dependencies:

1. Right click on __digidoc4j__
2. Choose __IvyIDEA -> Resolve for 'digidoc4j' module__

Finally setup CheckStyle rules like so:

1. Open __CheckStyle tool window__ 
2. Change rules to: __RIA__
3. Now press run and check that CheckStyle did not find any problems

Now You should be ready to run tests within IDEA.

__Note:__ ClearTSLCache takes long time so please be patient

# Releasing
1. Update the [release notes](https://github.com/open-eid/digidoc4j/blob/master/RELEASE-NOTES.txt)
2. Update the `publish.version` number in the [build.properties](https://github.com/open-eid/digidoc4j/blob/master/build.properties) file
3. Add a tag to the last commit (`public-*`) you want to release
4. Run `ant` to build the artifacts to the `dist` directory
5. Push the changes
6. [Draft a new release in Github](https://github.com/open-eid/digidoc4j/releases)
7. Choose the correct tag for the release, write something useful and upload the built artifacts
8. Publish the release