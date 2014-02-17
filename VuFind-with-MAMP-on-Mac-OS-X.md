N.B. It's easier to use [MAMPStack](VuFind with MAMPStack on Mac OS X) than MAMP, especially if you need PHP 5.3.

It's easiest to check out VuFind to /Applications/MAMP/htdocs/vufind, but the paths need to be updated accordingly (config.local.ini, vufind.sh, httpd-vufind.conf).

* The file httpd-vufind.conf needs to be copied to folder conf/apache/extra, which is found under MAMP application folder.
* There are different ways to install wget that's required by VuFind install script. Easiest is to download it from http://www.techtach.org/wget-prebuilt-binary-for-mac-osx-lion and put it in a folder that's in the path. The other is to use MacPorts:
    * Install Xcode from Apple Store (if you have Lion), Go to Xcode Preferences > Downloads; install Command Line Tools
    * Install MacPorts (http://http://www.macports.org/)
    * Install wget:
    
            sudo port install wget

* In MAMP the PEAR conf file is broken, so delete it:

        rm /Applications/MAMP/bin/php/php5.3.6/conf/pear.conf
       
* To use pecl to install the requisite modules, use the following command in terminal to set the PATH properly (change php path to the correct version as necessary):
    
        export PATH=/Applications/MAMP/Library/bin:/Applications/MAMP/bin/php/php5.3.6/bin:$PATH
    
* You probably also need to set the VUFIND_HOME:

        export VUFIND_HOME=/Applications/MAMP/htdocs/vufind
    
* Add httpd-vufind.conf from VuFind's base directory into /Applications/MAMP/conf/apache/extra and modify the paths in it accordingly:

        Alias /vufind /Applications/MAMP/htdocs/vufind/web
        <Directory /Applications/MAMP/htdocs/vufind/web/>

* Insert a line to load the extra conf into /Applications/MAMP/conf/apache/httpd.conf:
 
        Include /Applications/MAMP/conf/apache/extra/httpd-vufind.conf
    
* Done