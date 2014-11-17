Follow instructions at http://vufind.org/wiki/installing_the_php_oci_driver_for_oracle, but:

* Install the InstantClient from RPMs
* Don't create the symbolic links
* Also add a line for version 12.1 if that's the InstantClient version.

A sample oci8 configure path:
`instantclient,/usr/lib/oracle/12.1/client64/lib`

For PDO_OCI with RHEL 6, the installation path is /usr/... and a working configure command is:
`./configure --with-pdo-oci=instantclient,/usr,12.1`