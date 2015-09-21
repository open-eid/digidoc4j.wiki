# How to use it

## Simple signing example
Here is a simple example of creating and signing a container. 

This is a typical example of signing in the Web where the user provides a certificate to be used for signing and then signs the container by entering a pin code. 

```java
//Create a container with two text files to be signed
Container container = ContainerBuilder.
    aContainer().
    withDataFile("testFiles/legal_contract_1.txt", "text/plain").
    withDataFile("testFiles/legal_contract_2.txt", "text/plain").
    build();

//Get the certificate (with a browser plugin, for example)
X509Certificate signingCert = getSignerCertSomewhere();

//Get the data to be signed by the user
DataToSign dataToSign = SignatureBuilder.
    aSignature(container).
    withSigningCertificate(signingCert).
    withDigestAlgorithm(DigestAlgorithm.SHA256).
    buildDataToSign();

//Data to sign contains the digest that should be signed
byte[] digestToSign = dataToSign.getDigestToSign();

//Sign the digest
byte[] signatureValue = signDigestSomewhereRemotely(digestToSign, DigestAlgorithm.SHA256);

//Finalize the signature with OCSP response and timestamp (or timemark)
Signature signature = dataToSign.finalize(signatureValue);

//Add signature to the container
container.addSignature(signature);

//Save the container on a (hard) disk
container.saveAsFile("test-container.bdoc");
```

### Creating a new container
Let's create a new container with some data files. We use `ContainerBuilder` for creating new containers (and opening existing ones). We provide the container builder with all the necessary data and then invoke `build()` method on it that creates the container.

```java
Container container = ContainerBuilder.
    aContainer("BDOC").
    withDataFile("testFiles/legal_contract_1.txt", "text/plain").
    withDataFile("testFiles/legal_contract_2.txt", "text/plain").
    build();
```

### Getting data to sign
First we need to get the certificate that is used in signing the document. That certificate is used in calculating the data (digest) of the container to be signed.

```java
//Select the certificate with a browser plugin, for example
X509Certificate signingCert = getSignerCertSomewhere();
DataToSign dataToSign = SignatureBuilder.
    aSignature(container).
    withSigningCertificate(signingCert).
    buildDataToSign();
```