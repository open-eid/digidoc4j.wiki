# Questions & Answers

## Integrating with Web browsers
See a working example: [DigiDoc4j with hwcrypto.js example demo Web application](https://github.com/rvillido/digidoc4j-hwcrypto-demo)

It is possible to use DigiDoc4j when signing documents using a Web Browser (Chrome, Firefox, IE, Safari). A JavaScript framework called [hwcrypto.js](https://github.com/open-eid/hwcrypto.js) can be used to integrate digital signing functionality on a Web page. Take a look at [hwcrypto.js API description](https://github.com/open-eid/hwcrypto.js/wiki/ModernAPI). Note that the old `idCard.js` cannot be used anymore by Chrome and the new `hwcrypto.js` is asynchronous demanding a dynamic page with Ajax. Note also that `hwcrypto.js` works properly only over `HTTPS`.

In the [external signing example](https://github.com/open-eid/digidoc4j/wiki/Examples-of-using-it#simple-external-signing-example-eg-signing-in-web), the `getSignerCertSomewhere` method should return the certificate fetched by `hwcrypto.js` [getCertificate](https://github.com/open-eid/hwcrypto.js/wiki/ModernAPI#getcertificate) call. This returns a [certificate](https://github.com/open-eid/hwcrypto.js/wiki/ModernAPI#certificate) object. This is a hex string that can be turned into a byte array by using `DatatypeConverter.parseHexBinary(certificateInHex);` [for example](https://github.com/rvillido/digidoc4j-hwcrypto-demo/blob/master/src/main/java/ee/sk/hwcrypto/demo/signature/FileSigner.java#L75). You could then rename this method to `getSignerCertFromBrowser` instead.

In the same [external signing example](https://github.com/open-eid/digidoc4j/wiki/Examples-of-using-it#simple-external-signing-example-eg-signing-in-web), the `signDigestSomewhereRemotely` method should call the `hwcrypto.js` [sign method](https://github.com/open-eid/hwcrypto.js/wiki/ModernAPI#sign) that returns a [signature](https://github.com/open-eid/hwcrypto.js/wiki/ModernAPI#signature) object (in hex) that must be turned into a byte array. This can also be done by using `DatatypeConverter.parseHexBinary(signatureInHex);` [for example](https://github.com/rvillido/digidoc4j-hwcrypto-demo/blob/master/src/main/java/ee/sk/hwcrypto/demo/signature/FileSigner.java#L66). You could then rename the `signDigestSomewhereRemotely` method to `signDigestInBrowser` instead.

The Web signing front-end (JavaScript) functionality can be tested on the [hwcrypto.js demo page](https://open-eid.github.io/hwcrypto.js/sign.html). Take a look at an [example of signing with JavaScript](https://github.com/rvillido/digidoc4j-hwcrypto-demo/blob/master/src/main/resources/static/js/app.js#L118).

## If OCSP request has failed
If you get an error "Signature does not contain OCSP response" (OCSPRequestFailedException), then most likely your OCSP requests are not configured properly.
* If you are using DigiDoc4j in production mode (configuration is in PROD mode), then either
 * You must have an IP based access to the OCSP service (http://ocsp.sk.ee/)
 * Or your OCSP requests must be signed by an OCSP Access Certificate (juurdepääsutõend)
 * The Configuration class has the following methods for configuring OCSP: `setOCSPAccessCertificateFileName`, `setOCSPAccessCertificatePassword`, `setSignOCSPRequests`, `setOcspSource`
 * `digidoc4j.yaml` can also be configured with the following parameters: `DIGIDOC_PKCS12_CONTAINER`, `DIGIDOC_PKCS12_PASSWD` and `SIGN_OCSP_REQUESTS`.
* It is not necessary to sign OCSP requests in the test mode (if Configuration is in TEST mode)
 * If you are using test mode, then it is not possible to sign with production ID cards. Only test ID cards can be used in test mode.
 * You have to upload your test ID card signing certificate to the test OCSP service at [https://demo.sk.ee/upload_cert/](https://demo.sk.ee/upload_cert/). This would allow you to sign with your test ID card and the OCSP service would return a valid response.
 * The test TSL does not contain production certificates so it is not possible to create a valid signature with production ID card in test mode

## How to test with ID card?
* If you want to test with your production ID card then you have to test in the production (PROD) mode.
* If you want to test in the TEST mode, then you have to use test ID cards.
* It is not possible to test in the test mode using production ID cards.
* The test TSL does not contain production certificates so it is not possible to create a signature with production ID card in the test mode.
* [Here's an example of accessing smart card](https://github.com/open-eid/digidoc4j/wiki/Examples-of-using-it#signing-with-a-smart-card-or-other-hardware-module-using-pkcs11) on your device to sign with a physical ID card.

## Why is the library that slow?
DigiDoc4j is slow only in the first run, when it downloads the EU TSL (EU Trusted Lists of Certificates). TSL is refreshed once a day (by default) and it takes time to download (between 5-15 seconds).
* Only the first operation is slow when the TSL is being loaded.
* Additional operations are faster when the TSL is already in memory.
* TSL is loaded lazily - only when necessary. Looking at container and signature details does not trigger TSL download.
* It is possible to load TSL separately (e.g. in application startup) by calling `configuration.getTSL().refresh();`. This triggers TSL download and later operations (validations, signature creations) would not need to download TSL.
* TSL is downloaded once a day by default. It takes about 5-15 seconds to load.
* Make sure to use only one instance of the `Configuration` object. TSL is stored within the Configuration object memory.
* See the [performance tests results](https://github.com/open-eid/digidoc4j/wiki/Performance) of the library's operation times.

## How to add trust for new EU TSL signing certificates?
Trusted EU TSL signing certificates are used for validating the signature of the [root TSL](https://ec.europa.eu/information_society/policy/esignature/trusted-list/) published by the European Commission. 

DigiDoc4j library stores the trusted TSL signing certificates in a KeyStore, e.g. [keystore.jks](https://github.com/open-eid/digidoc4j/blob/master/digidoc4j/src/main/resources/keystore/keystore.jks).

In order to update the TSL keystore, do as follows:   
* Copy the trusted EU TSL signing certificates from EU Trusted List of Trust Service Providers. The latest trusted EU TSL signing certificate is published [here](https://ec.europa.eu/information_society/policy/esignature/trusted-list/tl-mp.xml) between Signature->KeyInfo->X509Data->X509Certificate tag.
![Certificate](https://github.com/open-eid/digidoc4j/wiki/tsl_example.png)
* Use [KeystoreGenerator.java](https://github.com/open-eid/digidoc4j/blob/master/digidoc4j/src/main/java/org/digidoc4j/main/KeystoreGenerator.java) to generate new KeyStore with the new certificates. 
* Use the newly generated KeyStore with DigiDoc4j. The default KeyStore location [keystore/keystore.jks](https://github.com/open-eid/digidoc4j/blob/master/digidoc4j/src/main/resources/keystore/keystore.jks) and password can be modified: 
  * with API methods [setTslKeyStoreLocation()](https://github.com/open-eid/digidoc4j/blob/master/digidoc4j/src/main/java/org/digidoc4j/Configuration.java) and [setTslKeyStorePassword()](https://github.com/open-eid/digidoc4j/blob/master/digidoc4j/src/main/java/org/digidoc4j/Configuration.java)
  * via [digidoc4j.yaml](https://github.com/open-eid/digidoc4j/blob/master/digidoc4j/src/main/resources/digidoc4j.yaml) configuration file, by using TSL_KEYSTORE_LOCATION and TSL_KEYSTORE_PASSWORD parameters.

Possible errors in log when LOTL is signed with new certificate digidoc4j is not trusting yet:
The certificate used to sign this token is not found or not valid!
<Indication>INDETERMINATE</Indication> <SubIndication>NO_CERTIFICATE_CHAIN_FOUND</SubIndication> The certificate chain for signature is not trusted, there is no trusted anchor.</Errors>


## How to sign with Estonian Mobile ID?
It is possible to sign BDOC and ASIC-E containers with Mobile ID DigiDoc Service by using two step external signing process. 

* Here's an [example](https://github.com/open-eid/digidoc4j/wiki/Examples-of-using-it#simple-external-signing-example-eg-signing-in-web) of doing two step external signing
* Here's an [example project](https://github.com/open-eid/mID_DigiDoc4J_demo) of using Mobile ID DigiDoc Service
* Signer's certificate can be retrieved by using DigiDocService GetMobileCertificate request
* Digest can be signed using MobileIdService MobileSignHash and GetMobileSignHashStatusRequest requests
* DigiDocService can be used with the following steps:
 1. Get the Mobile ID user's signer certificate (`GetMobileCertificate` request in DigiDocService)
 2. Create a container to be signed (using `ContainerBuilder`)
 3. Calculate digest to be signed (`dataToSign.getDigestToSign()`)
 4. Sign the digest with Mobile ID (using MobileSignHash and GetMobileSignHashStatusRequest requests in MobileIdService)
 5. Finalize the signature (`dataToSign.finalize(signatureValue)`)
 6. Add the signature to the container (`container.addSignature(signature)`)
* See the full [DigiDocService specification](http://sk-eid.github.io/dds-documentation/api/api_docs/#digital-signature-api), [DigiDocService WSDL](https://tsp.demo.sk.ee/dds_literal.wsdl) and [MobileIdService WSDL](https://digidocservice.sk.ee/v2/mid.wsdl)
* You need to request separate permissions from SK (Sertifitseerimiskeskus) to access the GetMobileCertificate `MobileSignHash` and `GetMobileSignHashStatusRequest` services. These two calls need special permissions in addition to the rest of the Mobile ID access.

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

## How to clear TSL cache?
* If you discover that the trusted certificates (like root CA, Timestamp etc) are not updated, then it might help to clear TSL cache.
* TSL is cached in two locations in the temp directory set with the `java.io.tmpdir` property:
 * `java.io.tmpdir/dss-cache-tsl`
 * `java.io.tmpdir/digidoc4jTSLCache`
* Depending on your operating system, the default `java.io.tmpdir` property may point to
 * `/tmp` on **Linux** (`/tmp/dss-cache-tsl` and `/tmp/digidoc4jTSLCache`)
 * `C:\Users\_admin_\AppData\Local\Temp\` i.e. `%TEMP%` on **Windows** (`%TEMP%\dss-cache-tsl` and `%TEMP%\digidoc4jTSLCache`)
 * Somewhere obscure like `/var/folders/_4/8979h_s11kvbylb3d5p_fydm0000gn/T/` on **OSX**. 
* Just delete all the files stored in the two directories

## How to survive with an older DigiDoc4j version and TSL version 5?
* If you are using DigiDoc4j version 1.0.3 and above, then everything works fine. TSL version 5 is supported in DigiDoc4j version 1.0.3 and above.
 * If there are any problems, then it is possible to disable the renewal of TSL and use an old copy of the TSL cache.
 * TSL renewal can be disabled by setting TSL cache renewal time for a longer period (6 month).
    * Setting cache expiration time in milliseconds programmatically: `configuration.setTslCacheExpirationTime(long cacheExpirationTimeInMilliseconds)`.
    * Setting `TSL_CACHE_EXPIRATION_TIME: 15778476000` in the `digidoc4j.yaml` configuration time. `15778476000` is 6 months in milliseconds.
 * Replace the TSL cache dir (`digidoc4jTSLCache` in your temp directory) with the old TSL version.
 * Here's a copy of TSL v4 cache directory content [tsl_cache.zip](https://dl.dropboxusercontent.com/u/58890226/DigiDoc4j/tsl_cache.zip)
* If you are using 1.0.2 or earlier version, then you have to keep the TSL cache on unchanged on TSL version 4.
 * TSL cache does not automatically renew in 1.0.2 and earlier versions.
 * If you delete the cache dir (`digidoc4jTSLCache`), then you have to restore it (keep a backup)

## Getting an error while trying to test
* If you get an error like this `java.io.FileNotFoundException: test-tsl/trusted-test-mp.sha2` (or `trusted-test-mp.xml`)
* Then take a look at [this](https://github.com/open-eid/digidoc4j/wiki/Using-test-TSL-lists)
* We do not include test certificates in DigiDoc4j jar file so it must be configured separately.
* **Great Harm** may happen if someone uses test certificates in production.


## Using a YAML file for configuration
* It is possible to configure DigiDoc4j using digidoc4.yaml file (in addition to setting parameters in the Configuration class)
* If you are using only BDoc/ASIC containers (creation and validation), then there are no mandatory parameters
* If you are creating and validating old legacy DDoc containers, then the certificates must be specified. Use the default [digidoc4.yaml](https://github.com/open-eid/digidoc4j/blob/master/resources/digidoc4j.yaml) file which contains the minimum required configuration for opening DDoc containers. Note that the default configuration contains both production and test certificates.
* This [digidoc4j.yaml example](https://github.com/open-eid/digidoc4j/blob/master/testFiles/yaml-configurations/digidoc_test_all_optional_settings.yaml) contains all the possible configuration parameters.

## How to configure logging?
* Following artifacts are used by Digidoc4J library for producing a log:
  * The Simple Logging Facade for Java (SLF4J)
  * logback-classic as the underlying logging framework
* The configuration file logback.xml must be defined; read more [about configuring logback from here](https://logback.qos.ch/manual/configuration.html).
* In order to drive logging of validation results, the configuration context is supplemented with a configuration parameter called "PrintValidationReport". This flag controls whether to print validation report result into dedicated log stream. By default this is inactive for "PROD" mode and active for "TEST" mode. Use configuration.setPrintValidationReport method or "PRINT_VALIDATION_REPORT" parameter in "yaml" file to change this behaviour.

## Which file extension to use?
* If you are creating **BDoc-TS** (new TimeStamp i.e. ASIC-E) containers (with `SignatureProfile.LT`), then use **.asice** file extension.
* If you are creating **BDoc-TM** (old TimeMark) containers (with `SignatureProfile.LT_TM`), then use **.bdoc** file extension.


## Is BDoc-TS (ASIC-E) format compatible with the old jDigidoc library?
* No, [jDigidoc](https://github.com/open-eid/jdigidoc) is not capable of opening BDoc-TS (new TimeStamp i.e. ASIC-E) containers.
* If the containers must be compatible with other systems still using the old jDigidoc library, then it is recommended to use the BDoc-TM (old TimeMark) format (with `SignatureProfile.LT_TM`) for compatibility.

## Does it support all European signatures?
Yes, DigiDoc4j supports all the signatures in the European Union that conform with the ASIC-E standard.
* Trust is based on EU TSL (Trust List). TSL contains CA certificates of all the EU countries.
* E.g. an ASIC-E container signed with a Belgian ID card would be perfectly valid.
* Right now, it is not possible to accept signatures only from a single country. Country filtering functionality will be added later [#109348844](https://www.pivotaltracker.com/story/show/109348844).

## Determining signature encryption algorithm
If you are using elliptic curve cryptography (ECC), then you have to set the signature encryption algorithm to be `ECDSA`.
* You can set the signature encryption algorithm by calling `SignatureBuilder.withEncryptionAlgorithm(EncryptionAlgorithm.ECDSA)`.
* The default signature encryption algorithm is `RSA`.
* Estonian Mobile ID uses ECC a lot.
* You can determine the token signature encryption algorithm by calling `certificate.getPublicKey().getAlgorithm()`.
 * It's either `RSA` or `EC` (meaning Elliptic Curve). 
 * If the certificate algorithm is `EC` then you have to set the signature encryption algorithm to `ECDSA`.
* If you use `RSA` encryption algorithm instead of `ECDSA`, then you get the following exception: `eu.europa.esig.dss.DSSException: Cryptographic signature verification has failed / Supplied key (org.bouncycastle.jcajce.provider.asymmetric.ec.BCECPublicKey) is not a RSAPublicKey instance`
* In the future, this will be done automatically by the library, check [the ticket](https://www.pivotaltracker.com/story/show/121839585)

## The application which is using DigiDoc4J fails on a clean shutdown?
A new shutdown hook was introduced in [release 2.1.0](https://github.com/open-eid/digidoc4j/releases/tag/public-2.1.0) for shutting down executor services and TSL validation job to provide cleaner application. Please read the documentation of [ShutdownHook](https://github.com/open-eid/digidoc4j/blob/develop/digidoc4j/src/main/java/org/digidoc4j/ShutdownHook.java) for a suggestion on how to act accordingly depending on the circumstances.

## Getting an IllegalArgumentException (from [release 2.1.1](https://github.com/open-eid/digidoc4j/releases/tag/public-2.1.1) onward)
* If you get an exception like this `java.lang.IllegalArgumentException: Not supported: http://javax.xml.XMLConstants/property/accessExternalDTD`)
* Be sure that your integration doesn't use Xalan or XercesImpl dependencies and uses a patched Java version (JDK7u40+, JDK8 or higher).
* Xalan and XercesImpl were used to patch XML vulnerabilities in older java versions. They should be discarded with higher versions because they override default Java XML security.
* If it is not possible to remove Xalan, then you can set your system property to override TransformerFactory : `System.setProperty("javax.xml.transform.TransformerFactory","com.sun.org.apache.xalan.internal.xsltc.trax.TransformerFactoryImpl")`