# Library improvement proposals
Here is the list of improvements that have been proposed to make the library and the API easier to use.

## Summary
- Make the API more user friendly by introducing [Builder Pattern](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#api-similar-to-builder-pattern)
- Move the methods to classes [where they should be](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#methods-related-to-signing-should-be-moved-to-the-signature-class)
- Improve the naming so the understanding methods would be more intuitive
- Support for adding and extending container implementations [in an easy way](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#possible-to-add-new-container-implementations-in-easy-way)
- Adding [Maven support](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#maven-support)
- See the [new API interface](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#the-new-api)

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

#### Better support for having programmable configuration in addition of `digidoc4j.yaml`
- Everything that is configurable in the YAML file could be configurable in the Configuration class as well
- YAML file could be optional

#### Clearly expressed naming
- The API method names should be obvious, straightforward, clearly expressed and easily understandable
- Many method names are confusing
- Bad examples of method names that are not clear without reading documentation or going into source code details
  - `prepareSigning` - Prepare what? Prepares signature for signing. Could be `prepareSignatureForSigning`
  - `addRawSignature` - What does RAW mean? Adds signature XML (XADES for BDoc). Could be `addSignatureXml(string)`
  - `signRaw` - Raw? How is it different from plain `sign`? Adds RSA signature value to the signature object after external signing and fetches OCSP response/timestamp. Could be `finalizeSignature()`.
  - `extendTo` - Extend what? Extends signature profile, could be `extendSignatureProfile`.

#### Exceptions
- Exceptions should be common for BDoc (DigiDoc4j and DSS) and jDigiDoc. Different libraries throw different exceptions for the same problems. DigiDoc4j should catch logical exceptions from underlying libraries and throw common exceptions.
- Exceptions coming from DSS are too general. Throwing only `DSSException` everywhere makes it very difficult to handle different error flows. Introduce specific exceptions instead of general `DSSException`.

#### Extendability without forking
- The architecture of DigiDoc4j and DSS should be extendable with custom functionality without maintaining a separate fork of the source code
- The library should be more universal and meet with everyone's needs
- Difficult to maintain a fork
- Risk of security vulnerabilities

#### Possible to add new container implementations in easy way
- Adding implementation with `Container.addContainerImplementation(Class impl)`
- Similar to `Security.addProvider()`
- Could be configurable, possibly via `Property`
- `Container.listImplementations()`
- Enum is not extendable, so using `Container.create(String format)`
- See the [solution with Builder Pattern](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#building-a-container-with-a-custom-container-implementation)
- https://www.pivotaltracker.com/story/show/81182256
- https://www.pivotaltracker.com/story/show/78116592

#### Use a [Factory](http://www.tutorialspoint.com/design_pattern/factory_pattern.htm) for creating container instances
- There is a bidirectional relationship between Container superclass and BDocContainer and DDocContainer sub-classes
- Container abstract class should be split between a Container interface and ContainerFactory

#### Change API so that you can extend signature not whole container
- https://www.pivotaltracker.com/story/show/81174196

#### Methods related to signing should be moved to the Signature class
- The problem is that Container contains too much information about the next signature to be created.
- The current solution violates [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle)
- Then it would be possible to create multiple signatures in parallel

#### Remove `container.getVersion()` method
- Seems to be unnecessary
- Implemented only for DDoc. NULL is returned in case of BDoc
- DDoc specific feature. Could be part of DDocContainer if someone is doing DDoc specific operations but should be removed from the main API.

#### It should not be possible to add or remove any files if a container contains a signature
- This is just a source of confusion and bugs
- Doesn't have any real life value to have a container with two signatures signing different data files
- Just because it's technically possible doesn't mean it should be allowed

#### Modifying signature ID should not be allowed
- What is the value of changing signature id (deterministic ID)? Why can't it be generated by the library?
- Remove `signature.setSignatureId(String signatureId)`

#### Remove unused `signature.getPolicy()` and `getSignaturePolicyURI()`
- If the container is DDOC then it returns an empty string. For a BDOC Signature it throws a NotYetImplementedException.
- Seems to be a BDoc implementation specific feature, should be moved to BDocContainer if those methods are necessary.

#### Remove `container.addRawSignature(byte)`
- This method adds full XML signature (XADES in case of BDoc) to the container
- This is very implementation specific as it depends on container type. You must already know the container type before you can add the XML signature. BDoc and DDoc have different formats.
- It is something that should belong to `BDocContainer` class or `DDocContainer` class. It should not be part of `Container` interface.
- Currently BDoc container throws NotYetImplementedException
- What's the use case? Why would anyone want to add their own XADES signatures if the library already does it?
- If someone has a very specific need, then they can extend the current container implementation and use it [like this](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#building-a-container-with-a-custom-container-implementation)

#### Util class for detecting digest algorithm for Estonian cards
- It would be nice to have a helper class for detecting digest algorithm for Estonian cards
- Something like `String digestAlgorithm = CardDetector.detectDigestAlgorithmForEstonianCard(X509Certificate)` which would return `"SHA256"` for example.
- Should not be part of the main API, because we want to keep the library more universal and without Estonian specifics.
- https://www.pivotaltracker.com/n/projects/1110130/stories/101576478

#### API similar to Builder Pattern
- See what [Builder Pattern](http://www.tutorialspoint.com/design_pattern/builder_pattern.htm) is
- The problem is that the developer who is using DigiDoc4j library must know too many DigiDoc4j implementation details and must learn too many details about digital signature process
- Builder Pattern would make it explicit and obvious for DigiDoc4j users how to use it. The API would be easily understandable.
- The sequence of calling API methods in a signing process would be easily understandable

##### Builder Pattern example
```java
Configuration configuration = new Configuration(Configuration.Mode.TEST);

//Build a container to be signed
Container container = ContainerBuilder.
    aContainer().
    withType("BDOC").
    withConfiguration(configuration).
    withDataFile("testFiles/test.txt", "text/plain").
    withDataFile("testFiles/document.pdf", "application/pdf").
    build();

//Build a signature
Signature johnSignature = SignatureBuilder.
    aSignature().
    withCity("Tallinn").
    withStateOrProvince("Harjumaa").
    withPostalCode("13456").
    withCountry("Estonia").
    withRoles("Manager", "Suspicious Fisherman").   //Java varargs can accept multiple strings
    withDigestAlgorithm(DigestAlgorithm.SHA256).
    withSignatureProfile(SignatureProfile.LT_TM).
    withSignatureToken(new PKCS12SignatureToken("testFiles/signout.p12", "password".toCharArray())).
    withContainer(container).
    invokeSigning();

container.addSignature(johnSignature);
container.saveAsFile("prototype.bdoc");
```

##### Builder Pattern example with external signing
```java
Container container = ContainerBuilder.
    aContainer().
    withType("BDOC").
    withDataFile("testFiles/test.txt", "text/plain").
    withDataFile(inputStream, "streamedFile.txt", "text/plain").
    build();

X509Certificate signerCert = getSignerCertSomewhere(); //Select the certificate with a browser plugin, for example

Signature lucySignature = SignatureBuilder.
    aSignature().
    withRoles("Head of Potatoes").
    withDigestAlgorithm(DigestAlgorithm.SHA256).
    withProfile(SignatureProfile.LT).
    withContainer(container).
    withSignerCertificate(signerCert).
    buildDataToSign();

byte[] dataToSign = lucySignature.getDataToSign();  //Digest to be signed
byte[] signatureValue = signDigestSomewhereRemotely(dataToSign, lucySignature.getDigestAlgorithm()); //Sign the digest with a browser plugin, for example
lucySignature.finalize(signatureValue);
container.addSignature(lucySignature);

OutputStream outputStream = container.saveAsStream(); //Container stream can be saved to database, downloaded by user etc
```

##### Building a container with a custom container implementation
- Adding new container types in runtime
- [The problem](https://github.com/open-eid/digidoc4j/wiki/Improvement-proposals#possible-to-add-new-container-implementations-in-easy-way)
```java
//PDFContainer.class implements Container interface
ContainerBuilder.addContainerImplementation(PDFContainer.class, "PDF");

Container container = ContainerBuilder.
    aContainer().
    withType("PDF").
    withDataFile("testFiles/test.txt", "text/plain").
    build();

// Returns "PDF"
String containerType = container.getType();
```

## The new API
Here are the main API interfaces and classes.
This is simplified Java code example to for better overview - all methods are public and all instance variables are private with getters and setters.
### Container
```java
public class ContainerBuilder {
    static void addContainerImplementation(Class impl, String containerType);
    static ContainerBuilder aContainer();
    ContainerBuilder withType(String containerType);
    ContainerBuilder withConfiguration(Configuration configuration);
    ContainerBuilder withDataFile(String path, String mimeType);
    ContainerBuilder withDataFile(File file, String mimeType);
    ContainerBuilder withDataFile(InputStream is, String fileName, String mimeType);
    Container build();
}

public interface Container {
    DataFile addDataFile(String path, String mimeType);
    DataFile addDataFile(InputStream is, String fileName, String mimeType);
    DataFile addDataFile(File file, String mimeType);
    void addSignature(Signature signature);
    void setConfiguration(Configuration configuration);
    List<DataFile> getDataFiles();
    String getType(); //Returns container type "BDOC" or "DDOC"
    List<Signature> getSignatures();
    void removeDataFile(DataFile file);
    void removeSignature(Signature signature);
    void extendSignatureProfile(SignatureProfile profile);
    File saveAsFile(String fileName);
    InputStream saveAsStream();
    ValidationResult validate();
}
```

### Signature
```java
public class SignatureBuilder {
    static SignatureBuilder aSignature();
    SignatureBuilder withCity(String city);
    SignatureBuilder withStateOrProvince(String state);
    SignatureBuilder withPostalCode(String postalCode);
    SignatureBuilder withCountry(String country);
    SignatureBuilder withRoles(String... roles);
    SignatureBuilder withDigestAlgorithm(DigestAlgorithm digestAlgorithm);
    SignatureBuilder withSignatureProfile(SignatureProfile signatureProfile);
    SignatureBuilder withSignatureToken(SignatureToken signatureToken);
    SignatureBuilder withSignerCertificate(X509Certificate signerCert);
    SignatureBuilder withContainer(Container container);
    Signature buildDataToSign();
    Signature invokeSigning();
}

public interface Signature {
    SignatureParameters getSignatureParameters();
    void setSignatureParameters(SignatureParameters parameters);
    DigestAlgorithm getDigestAlgorithm();
    byte[] getDataToSign();
    void finalize(byte[] signatureValue);
    Date getSigningTime();
    String getSignatureMethod();
    OCSPResponse getOcspResponse();
    TimeStamp getTimeStamp();
    SignatureValidationResult validate();
    SignatureValidationResult validate(Validate validationType);
}

public class SignatureParameters {
    String signatureId;
    String city;
    String stateOrProvince;
    String postalCode;
    String country;
    List<String> signerRoles;
    DigestAlgorithm digestAlgorithm;
    EncryptionAlgorithm encryptionAlgorithm;
    SignatureProfile signatureProfile;
    X509Certificate signingCertificate;
    //Getters and setters
}

public class OCSPResponse {
    X509Cert ocspCertificate;
    byte[] nonce;
    Date producedAt;
    //Getters and setters
}

public class TimeStamp {
    X509Cert certificate;
    Date creationTime;
    //Getters and setters
}
```