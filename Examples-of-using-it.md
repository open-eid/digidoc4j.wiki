# How to use it

## Simple signing example
Here is a simple example of creating and signing a container.

```java
Container container = ContainerBuilder.
    aContainer().
    withDataFile("testFiles/legal_contract_1.txt", "text/plain").
    withDataFile("testFiles/legal_contract_2.txt", "text/plain").
    build();

//Select the certificate with a browser plugin, for example
X509Certificate signingCert = getSignerCertSomewhere();

//Get the data to be signed by the user
DataToSign dataToSign = SignatureBuilder.
    aSignature(container).
    withSigningCertificate(signingCert).
    buildDataToSign();


```

### Creating a new container
Let's create a new container with some data files. We use `ContainerBuilder` for creating new containers (and opening existing ones). We provide the container builder with all the necessary data and then invoke `build()` method on it that creates the container.

```java
Container container = ContainerBuilder.
    aContainer().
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