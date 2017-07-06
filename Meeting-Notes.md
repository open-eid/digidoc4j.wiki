## 2017-06-26
* Next release (1.0.6) planned on 30.06.2017
* Discussed logging on issues with (missing) certificates
* Discussed the future of the CDOC format and support for it in Java (other than JDigiDoc)
* Moving to DSS 5.0 is expected to be finished by the end of the summer


## 2017-05-29
* CGI is the new development partner for DD4J
* 1.0.6 release is planned for 30.06.2017
* Discussed DSS 5.0 integration (the effort needed and the affect on end-users)
* Ivy vs Maven, the plan is to migrate away from Ivy and start using Maven
* Early beta release next week
* ASIC-S **_validation_** support is planned to be added in 1.0.7


* Next meeting 26.06.2017 14:00-16:00 @RIA

## 2016-10-04
* Overview of the work done since last meeting:
 * Hashcode support PR has been merged to the underlying Apache Santuario library, waiting for 2.0.8 to be released and inclunded in DSS 4.8
 * Added support for extending EPES signature to LT_TM profile
 * Added support for automatically determining if ECC signature algorithm
 * Updated to DSS 4.7.RC2
* Work on parallel signature validation is in process
* 1.0.5 is expected to be released by the end of October
* Discussed ending support for creating new DDOC containers
 * Technical means to enforce it
 * Planning and scheduling


* Next meeting 25.10.2016 12:00-13:30 @RIA

## 2016-08-16
* Version [[1.0.4 | https://github.com/open-eid/digidoc4j/releases/tag/public-1.0.4]] was released 07.07.2016.
 * Uses DSS version 4.7.RC1
 * Supports country based TSL loading.
 * German, Norwegian and Croatian TSL are being ignored for not being compliant.
* Overview of new backlog items raised by integrators.
* Discussed how to handle JDigiDoc issues rising from security updates to underlying dependencies. The position remains the same, JDigiDoc is no longer officially supported and no further updares should be expected.
* Discussed validation compatibility with Latvia and Lithuania (How to handle situations where the card is temporarily suspended and then reactivated).


* Next meeting 04.10.2016 12:00-13:30 @RIA

## 2016-06-28
* Overview of the upcoming 1.0.4 release and what has already been published in the beta releases.
* DSS 4.7 integration is planned to be completed by the end of June.
* TSL loading by country might make it into 1.0.4 if time allows.
* 1.0.5 release is planned for 03.10.2016
* Discussed the need for hashcode-like ASIC-E (containers without data files, only the hash and a signature), should be possible through DSS.
* Discussion on how to handle situations where the card is temporarily suspended and reactivated, how to treat the time period when the card was suspended?
  * Lithuania for example makes the assumption that if the card has been reactivated then it can be treated as if it has always been active and valid…
* Where possible methods should return an empty container instead of returning null to reduce the need for null pointer checks by the integrators.


* Next meeting 16.08.2016 12:00-13:30 @RIA

## 2016-05-24
 * Lets keep a public memo of F2F meetings (here)
 * Discussion of what was in [release:1.0.3] and planned in current 1.0.4beta
 * Suggestion: verify the integrity of the container (or even signature validity) and notify the difference in naming (addSignature -> checks, addUnverifiedSignatur -> does not check)
 * v.next shall include the generated OCSP/TS type in the user agent.
 * What to do with EU-TSL in private sector? "Strange faraway countries" -> No specific suggestions from RIA
 * Discussion of [[performance testing|Performance]]
 * PKCS#11 - should be split into two sections: smooth integration with DD4J + most of actual cross-platform, country-specific hacks and knowhow in separate minilibrary.
 * Proxy - for starters OCSP + TSP, later authentication and TSL
 * Need for a huge table with country-specific gotchas
 * Need to document TSL loading on first start.
 * libdigidocpp is the only implementation that does strict schema validation, where SignatureProductionPlaceType order is important. It makes sense to relax parsing requirements (but still produce strict)
 * [[Roadmap|Roadmap-2016]] for 2016

* Next meeting 28.06.2016 12:00-13:30 @RIA