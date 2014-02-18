N.B. It's easier to use [MAMPStack](VuFind with MAMPStack on Mac OS X) than MAMP, especially if you need PHP 5.3.

It's easiest to check out VuFind to /Applications/MAMP/htdocs/vufind, but the paths need to be updated accordingly (config.local.ini, vufind.sh, httpd-vufind.conf).

* For example, httpd-vufind.conf could look like this after modifying it:

        Alias /vufind /Applications/MAMP/htdocs/vufind/web
        <Directory /Applications/MAMP/htdocs/vufind/web/>

* There are different ways to install wget that's required for the VuFind install script to run. Easiest is to download it from http://www.techtach.org/wget-prebuilt-binary-for-mac-osx-lion and put it in a folder that's in the path. The other is to use MacPorts:
    * Install Xcode from Apple Store (if you have Lion), Go to Xcode Preferences > Downloads; install Command Line Tools
    * Install MacPorts (http://http://www.macports.org/)
    * Install wget:
    
            sudo port install wget

* In MAMP the PEAR conf file is broken, so delete it (change php path to the correct version as necessary):

        rm /Applications/MAMP/bin/php/php5.5.3/conf/pear.conf
       
* To use pecl to install the requisite modules, use the following command in terminal to set the PATH properly (change php path to the correct version as necessary):
    
        export PATH=/Applications/MAMP/Library/bin:/Applications/MAMP/bin/php/php5.5.3/bin:$PATH

    * The first folder in the path above contains mysql related scripts
    * The second folder in the path should contain php/pear scripts you want to use
    * You may need to add also your wget folder to path
    
* You probably also need to set the VUFIND_HOME (change path to correspond to your vufind installation):

        export VUFIND_HOME=/Applications/MAMP/htdocs/vufind
    
* Copy httpd-vufind.conf from VuFind's base directory to /Applications/MAMP/conf/apache/extra

* Insert a line to load the extra conf into /Applications/MAMP/conf/apache/httpd.conf:
 
        Include /Applications/MAMP/conf/apache/extra/httpd-vufind.conf

* Copy config.ini.sample to config.ini. 
    * There are also other sample ini files in the web/conf folder that need to be copied / renamed for certain functionalities to work.
        * For example, prefilters.ini.sample.

* Done. The previous steps should allow you to successfully do the following:
    * Install VuFind
        * Start MySQL, Apache and PHP servers
            * Run application file MAMP in /Applications/MAMP/
            * Click Start Servers in the dialog box that opens up
        * Start Run VuFind's installation script 
            * File install in your VuFind folder
            * command ./install
            * You need to give your mysql root password when the script runs
                * Your root password is probably "root", but can be check this in the page that opens up when you click "Open start page" in the MAMP dialog 
    * Start Solr by running vufind.sh start (or vufind.bat start) unless you're using a central Solr instance
        * Command ./vufind.sh start