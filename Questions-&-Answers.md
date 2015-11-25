# Questions & Answers

## How to sign with Estonian Mobile ID
It is possible to sign BDOC and DDOC containers with Mobile ID DigiDoc Service by using two step external signing process. 

* Here's an [example](https://github.com/open-eid/digidoc4j/wiki/Examples-of-using-it#simple-external-signing-example-eg-signing-in-web) of doing two step external signing
* Signer's certificate can be retrieved by using DigiDocService GetMobileCertificate request
* Digest can be signed using DigiDocService MobileSignHashRequest request
* The use of DigiDocService MobileCreateSignature is deprecated and the signature response as a full XAdES signature cannot be added to BDOC containers. Do not use it
* See the full [DigiDocService specification](https://www.sk.ee/upload/files/DigiDocService_spec_est.pdf)

## Using DDoc containers in multi-threaded environment
Since DigiDoc4j uses jDigidoc library for handling DDoc containers, then it has the same problems that using jDigidoc has in multi-threaded environment. DigiDoc4j has solved most of those issues internally, but it is highly recommended to use a different temporary directory for each DDoc container, especially when opening existing containers.
* Use `ContainerBuilder.usingTempDirectory(String path)` to specify a temporary directory for opening existing DDoc containers. The path should be unique for each container.
* It is possible to initialize jDigidoc's `ConfigManager` manually (if you really need to) by calling `ConfigManagerInitializer.forceInitConfigManager`. Note that this is not a thread-safe operation, i.e. if multiple threads are handling DDoc containers at the same time, then calling this operation can cause weird side-effects. Use it wisely. Also note that it is not necessary to call this operation in normal circumstances, because DigiDoc4j already handles it by calling it only once and during initialization of the first DDoc container.

## Does it really download all the TSL files every time?
* Quick answer: No
* Slightly longer answer: it uses caching so all the TSL files are downloaded only once and refreshed when necessary (when they expire).
* If you see log messages like `Downloading TrustStatusList for 'AT' from url='https://www.signatur.rtr.at/currenttl.xml'` then it doesn't mean that the files are actually being downloaded. They could be taken from the cache.
* The reason why the log messages are misleading is that DigiDoc4j uses underlying DSS (Digital Document Service) library and that's how this information is logged there.
* If you are interested in seeing if cached files are used or not, then this information is logged with the Debug level in the DSS library under `eu.europa.ec.markt.dss.validation102853.https.FileCacheDataLoader` class. It is possible to enable logs by adding the following line `<logger name="eu.europa.ec.markt.dss.validation102853.https.FileCacheDataLoader" level="DEBUG"/>` to the `logback.xml` file.
* It is possible to switch off those confusing download logs by adding those lines to the `logback.xml` file:
```xml
<logger name="eu.europa.ec.markt.dss.validation102853.tsl.TrustedListsCertificateSource" level="WARN"/>
<logger name="eu.europa.ec.markt.dss.validation102853.SignedDocumentValidator" level="WARN"/>
<logger name="eu.europa.ec.markt.dss.signature.validation.xades.XAdESCertificateSource" level="WARN"/>
```

## Getting an error while trying to test
* If you get an error like this `java.io.FileNotFoundException: test-tsl/trusted-test-mp.sha2` (or `trusted-test-mp.xml`)
* Then take a look at [this](https://github.com/open-eid/digidoc4j/wiki/Using-test-TSL-lists)
* We do not include test certificates in DigiDoc4j jar file so it must be configured separately.
* Great Harm may happen if someone uses test certificates in production.