# Library improvement proposals
Here is the list of improvements that have been proposed to make the library and the API easier to use.

## Summary
- See the list of [proposals](#ideas-and-Proposals)
- See the list of [accepted and implemented improvements](accepted-and-implemented-improvements)

## Ideas and Proposals

Here is a list of proposals that may or may not be included to the new API.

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
- https://www.pivotaltracker.com/story/show/101127396

#### Better support for having programmable configuration in addition of `digidoc4j.yaml`
- Everything that is configurable in the YAML file could be configurable in the Configuration class as well
- YAML file could be optional

#### Exceptions
- Exceptions should be common for BDoc (DigiDoc4j and DSS) and jDigiDoc. Different libraries throw different exceptions for the same problems. DigiDoc4j should catch logical exceptions from underlying libraries and throw common exceptions.
- Exceptions coming from DSS are too general. Throwing only `DSSException` everywhere makes it very difficult to handle different error flows. Introduce specific exceptions instead of general `DSSException`.

#### Change API so that you can extend signature not whole container
- https://www.pivotaltracker.com/story/show/81174196

#### Util class for detecting digest algorithm for Estonian cards
- It would be nice to have a helper class for detecting digest algorithm for Estonian cards
- Something like `String digestAlgorithm = CardDetector.detectDigestAlgorithmForEstonianCard(X509Certificate)` which would return `"SHA256"` for example.
- Should not be part of the main API, because we want to keep the library more universal and without Estonian specifics.
- https://www.pivotaltracker.com/n/projects/1110130/stories/101576478

# Accepted and implemented improvements
Here is the list of improvement proposals that have been accepted and implemented by the library.

#### API similar to Builder Pattern
- See what [Builder Pattern](http://www.tutorialspoint.com/design_pattern/builder_pattern.htm) is
- The problem is that the developer who is using DigiDoc4j library must know too many DigiDoc4j implementation details and must learn too many details about digital signature process
- Builder Pattern would make it explicit and obvious for DigiDoc4j users how to use it. The API would be easily understandable.
- The sequence of calling API methods in a signing process would be easily understandable

#### Rename `container.addRawSignature(byte)` to `addAdesSignature(byte)`
- This method adds full XAdES or CADES signature to the container.
- Both BDoc and DDoc use XAdES signatures.
- Currently BDoc container throws NotYetImplementedException
- What's the use case? Why would anyone want to add their own XADES signatures if the library already does it?
 - Answer: Sometimes users get XAdES signature from an external system (e.g. from DigiDoc Service)

#### Remove unused `signature.getPolicy()` and `getSignaturePolicyURI()`
- If the container is DDOC then it returns an empty string. For a BDOC Signature it throws a NotYetImplementedException.
- Seems to be a BDoc implementation specific feature, should be moved to BDocContainer if those methods are necessary.

#### Remove `container.getVersion()` method
- Seems to be unnecessary
- Implemented only for DDoc. NULL is returned in case of BDoc
- DDoc specific feature. Could be part of DDocContainer if someone is doing DDoc specific operations but should be removed from the main API.

#### Methods related to signing should be moved to the Signature class
- The problem is that Container contains too much information about the next signature to be created.
- The current solution violates [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle)
- Then it would be possible to create multiple signatures in parallel

#### Use a [Factory](http://www.tutorialspoint.com/design_pattern/factory_pattern.htm) for creating container instances
- There is a bidirectional relationship between Container superclass and BDocContainer and DDocContainer sub-classes
- Container abstract class should be split between a Container interface and ContainerFactory
- Right now ContainerBuilder and SignatureBuilder use a factory mechanism

#### Possible to add new container implementations in easy way
- Adding implementation with `Container.addContainerImplementation(Class impl)`
- Similar to `Security.addProvider()`
- Could be configurable, possibly via `Property`
- `Container.listImplementations()`
- Enum is not extendable, so using `Container.create(String format)`
- See the [solution with Builder Pattern](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#building-a-container-with-a-custom-container-implementation)
- https://www.pivotaltracker.com/story/show/81182256
- https://www.pivotaltracker.com/story/show/78116592

#### Extendability without forking
- The architecture of DigiDoc4j and DSS should be extendable with custom functionality without maintaining a separate fork of the source code
- The library should be more universal and meet with everyone's needs
- Difficult to maintain a fork
- Risk of security vulnerabilities

#### Clearly expressed naming
- The API method names should be obvious, straightforward, clearly expressed and easily understandable
- Many method names are confusing
- Bad examples of method names that are not clear without reading documentation or going into source code details
  - `prepareSigning` - Prepare what? Prepares signature for signing. Could be `prepareSignatureForSigning`
  - `addRawSignature` - What does RAW mean? Adds signature XML (XADES for BDoc). Could be `addSignatureXml(string)`
  - `signRaw` - Raw? How is it different from plain `sign`? Adds RSA signature value to the signature object after external signing and fetches OCSP response/timestamp. Could be `finalizeSignature()`.
  - `extendTo` - Extend what? Extends signature profile, could be `extendSignatureProfile`.

#### Remove `container.getDataFile(int index)`
- Index of a data file does not have any meaning. This is implementation details how data files are stored.
- BDoc uses Map to store files and indices don't have any meaning
- File name and path is also not good, because they are not unique in DDoc container. It can have multiple files with the same path.
- Different container implementations could have a different way of handling data files.
- Use `getDataFiles()` to iterate through all the data files
- https://www.pivotaltracker.com/story/show/73959816

#### Remove `container.getSignature(int index)` and `removeSignature(int id)`
- Same arguments as with `getDataFile(int index)`
- Use signature object instead: `removeSignature(Signature signature)`
- Signature reference would be much better parameter to use so it would not depend on underlying implementation.
- Different container implementations could have a different way of handling signatures. 

#### Improvements to `container.prepareSigning(signerCertificate)`
- Input parameter should be `Signer` object where it's possible to change the profile and other signature parameters.
- Should return `Signature` object where it's possible to get digest and hash that is going be signed.
- `Signature` object should have `setSignatureValue` method and `extendTo` method

#### `container.addDataFile(File file, String mimeType)`
- Method for adding data files with `java.io.File`