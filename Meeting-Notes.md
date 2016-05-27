## 24.05.2016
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