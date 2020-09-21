# 4.X.X (Master branch)

## 4.2.0 - February 

## 4.1.0 - November 2020
* DSS 5.7

## 4.0.0 - February 2020
* Base library updates
* Logging cleanup

## 4.0.0 RC1 - December 2019

**4.0.0-RC.1 introduces breaking changes compared to 3.x.x version.**
* Required minimum Java version increased to 8
* Started to use DSS version 5.5 (sd-dss.5.5.d4j.1)
* Enabled SSL certificate validation enforcement + added default TSL truststore for PROD mode.
* Additional checks for XAdES signature validation.
* Reduced logging of personal information at INFO level
* Dependencies update

# 3.X.X (3.x.x branch)
**Support for 3.x.x branch ends at December 2020**

**No further updates are currently planned for 3.x.x branch.**

## 3.3.1 - February 2020

* Fix for creating LT level signature without OCSP
* Removal of system information being exposed via User-Agent (zip comments and request headers)
* Base library updates