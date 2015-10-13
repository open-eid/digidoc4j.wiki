# A question & an answer

## How to sign with Estonian Mobile ID
It is possible to sign BDOC and DDOC containers with Mobile ID DigiDoc Service by using two step external signing process. 

* Here's an [example](https://github.com/open-eid/digidoc4j/wiki/Examples-of-using-it#simple-external-signing-example-eg-signing-in-web) of doing two step external signing
* Signer's certificate can be retrieved by using DigiDocService GetMobileCertificate request
* Digest can be signed using DigiDocService MobileSignHashRequest request
* The use of DigiDocService MobileCreateSignature is deprecated and the signature response as a full XAdES signature cannot be added to BDOC containers. Do not use it
* See the full [DigiDocService specification](https://www.sk.ee/upload/files/DigiDocService_spec_est.pdf)