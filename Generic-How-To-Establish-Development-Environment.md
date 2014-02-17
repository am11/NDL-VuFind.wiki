# Establishing a Development Environment
Here are some generic instructions on how to establish a usable development environment for VuFind.

* PDO_OCI or OCI8 are only needed for Oracle connection to Voyager and slightly painful (or impossible, depending on the OS) to install.
* Install Apache, MySQL (or Postgresql) and PHP. XAMPP or [MAMPStack](VuFind with MAMPStack on Mac OS X) are viable alternatives, and on Windows you can also follow instructions at http://vufind.org/wiki/installation_windows. Note also that apart from the configuration files, the installation instructions at http://vufind.org/wiki/installation should apply.
    * on Debian, you might want to install php5 before apache2 to help apt-get in choosing the right dependencies -Jb
* Check out VuFind from GitHub
* Copy web/conf/config.local.ini.sample to web/conf/config.local.ini and edit accordingly
* Copy vufind.sh.sample to vufind.sh and edit paths as necessary
* Run VuFind's installation script (install or install.bat)
    * Note: the install script contains also hard-coded VUFIND_HOME path in DEFAULT_VUFIND
    * How does VuFind find right MySQL and PEAR installations to modify?
* Start Solr by running vufind.sh start (or vufind.bat start) unless you're using a central Solr instance 