In testing environment, it is possible to use test TSL lists for validating signatures that have been created with test certificates. 

* **Master test TSL** list that points to the national test TSL can be found at https://demo.sk.ee/TSL/tl-mp-test-EE.xml
* **National test TSL** list that contains SK (Estonian CA) test certificates and other data is available at https://demo.sk.ee/TSL/EE_T.xml. National TSL URL is registered in master TSL, the library derives the URL value automatically from the master list.  
* **Master test TSL signing certificate**, needed for validating the list's signature, can be downloaded from https://demo.sk.ee/TSL/trusted-test-tsl.crt

## Setup options for using test TSL
You can determine the TSL list that is used by the library either in the digidoc4j.yaml configuration file or directly via the API. 
### digidoc4j.yaml configuration file
Set the TSL_LOCATION configuration parameter to refer to the test TSL location:  

```
TSL_LOCATION: https://demo.sk.ee/TSL/tl-mp-test-EE.xml
```
### API
```
Configuration configuration = new Configuration(Configuration.Mode.TEST);
configuration.setTslLocation("https://demo.sk.ee/TSL/tl-mp-test-EE.xml");
```