# DigiDoc4j
DigiDoc4j is a Java library for digitally signing documents and creating digital signature containers of signed documents.

# Features
* Creating and validating BDOC 2.1 containers 
* Creating and validating DDOC containers

# BDOC container format
* Has .bdoc extension
* Supports two signature formats: BDOC-TM and BDOC-TS
* BDOC-TM signature format with a time-mark ensuring long-term proofability of the authenticity of the signature. This format has been used as a default digital signature format in Estonia since 2015. It is based on ASiC-E LT-TM signature format.
* BDOC-TS signature format with a time-stamp. In contrast to the BDOC-TM format, long-term proofability of the authenticity of the signature is ensured by time-stamps. It is based on the ASiC-E LT signature format which is highly compliant with the international standards.
* See the [BDOC 2.1.2 specification](http://id.ee/public/bdoc-spec212-eng.pdf)

# How to use it
* Take a look at the [examples](https://github.com/open-eid/digidoc4j/wiki/Examples-of-using-it)
* See the full [DigiDoc4j API](http://open-eid.github.io/digidoc4j/) description
* Download the latest [release](https://github.com/open-eid/digidoc4j/releases)

# Licence
* LGPL (GNU Library General Public License, see LICENSE.LGPL)
* © Estonian Information System Authority