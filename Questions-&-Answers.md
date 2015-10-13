# A question & an answer

## How to sign with Estonian Mobile ID
It is possible to sign BDOC and DDOC containers with Mobile ID DigiDoc Service by using two step external signing process. 

* Here's an [example](https://github.com/open-eid/digidoc4j/wiki/Examples-of-using-it#simple-external-signing-example-eg-signing-in-web) of doing two step external signing
* Signer's certificate can be retrieved by using DigiDocService GetMobileCertificate request
* Digest can be signed using DigiDocService MobileSignHashRequest request