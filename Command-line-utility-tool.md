# Command line utility tool overview

It is possible to use the library directly from the command line.

## Setting up the utility

The utility is distributed as a zip file with the name `digidoc4j-util-*.zip` (where * is the actual version number). Unzip the file to a directory of your choice. From that directory you can now run it:

`java -jar digidoc4j-util.jar`

## Sample of using the digidoc4j utility

In the following subsection some examples are provided for using the utility.

## Creating a container

A valid BDOC container contains at least one document and is signed. To create such a container:

`java -jar digidoc4j-util.jar -in "<output_file_name_and_path>" -add "<input_file_name_and_path>" "<mime_type>" -pkcs12 "<pkcs12_token_file>" "<pkcs12_token_password>"`

### Using the time-mark signature profile

To sign a container using the time-mark protocol you need to specify the signature profile using the `-profile` option `LT_TM`:

`java -jar digidoc4j-util.jar -in "<output_file_name_and_path>" -add "<input_file_name_and_path>" "<mime_type>" -profile LT_TM -pkcs12 "<pkcs12_token_file>" "<pkcs12_token_password>"`

Example: `java -Ddigidoc4j.mode=TEST -jar digidoc4j-util.jar -in test.bdoc -add dds_acrobat.pdf application/pdf -pkcs11 /usr/local/lib/opensc-pkcs11.so 22975 2`

### Creating multiple signed containers

To create signatures of all the files within a directory, you need to specify the input directory containing data files, and output directory where the signed containers will be saved.

`java -jar digidoc4j-util.jar -inputDir "<input_directory_path>" -mimeType "<mime_type (optional)>" -outputDir "<output_directory_path>" -pkcs11 "<pkcs11_module_path>" "<pkcs11_token_pin_password>" "<pkcs11_slot_index>"`

e-tokens which are bought from SK are initialized in FIPS 140-2 or EAL4+ CC v3.1 rez mode. Thanks to that PIN-code cannot be cached without adding PIN-caching to script. This means that you cannot use `-inputDir`, but can use only `-in` parameter with those tokens.

## Validation

The utility performs validation when specifying the `-verify` or `-v` option. The output shows all signatures and their statuses as well as all errors:

`java -jar digidoc4j-util.jar -in "<input_file_name_and_path>" -verify`

In order to see validation warnings in addition to the errors you must specify the `-warnings` or `-w` option:

`java -jar digidoc4j-util.jar -in "<input_file_name_and_path>" -verify -warnings`

## Test mode

It is possible to invoke the library in test mode by adding `-Ddigidoc4j.mode=TEST`. This will use the test TSL and accepts test ID cards.

`java -Ddigidoc4j.mode=TEST -jar digidoc4j-util.jar`