I get the following error while trying to send an OCSP request. Any reason why this error might be the case?

`Exception in thread "main" (Signature ID: id-3c1fc20ef1ad1359936910d6923459bb) - OCSP request failed. Please check GitHub Wiki for more information: https://github.com/open-eid/digidoc4j/wiki/Questions-&-Answers#if-ocsp-request-has-failed
	at org.digidoc4j.impl.asic.AsicSignatureFinalizer.validateOcspResponse(AsicSignatureFinalizer.java:168)
	at org.digidoc4j.impl.asic.AsicSignatureFinalizer.createSignature(AsicSignatureFinalizer.java:111)
	at org.digidoc4j.impl.asic.AsicSignatureFinalizer.finalizeSignature(AsicSignatureFinalizer.java:87)
	at org.digidoc4j.DataToSign.finalize(DataToSign.java:93)
	at org.example.DigidocTest.main(DigidocTest.java:69)`