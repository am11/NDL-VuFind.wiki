Follow instructions at http://vufind.org/wiki/installing_the_php_oci_driver_for_oracle, but do also the following change:

in pdo_oci.c:34: replace function_entry with zend_function_entry

A sample oci8 configure path:
`instantclient,/usr/lib/oracle/12.1/client64/lib`