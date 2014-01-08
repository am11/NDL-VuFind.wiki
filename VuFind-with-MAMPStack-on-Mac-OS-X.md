# VuFind with MAMPStack on Mac OS X

Before starting with MAMPStack, retrieve the VuFind code to a directory of your choice. It does not need to be in the MAMPStack directory. 

1. Download MAMPStack with PHP 5.3 or 5.4 from App Store or <http://bitnami.org/stack/mampstack>. If you install from App Store, it makes things easier to create a symbolic link to the Resources directory in the app:
 
        ln -s /Applications/MampStack.app/Contents/Resources/app ~/mampstack
    
    This way you can initialize the environment on command line by entering the following command:
    
        source ~/mampstack/use_mampstack
        
    There may still be an issue with the App Store version that prevents command line php etc. from working. See <http://community.bitnami.com/t/mysql-illegal-instruction-4/10795> for workaround. For now, the package from the web site may be less of a hassle. 
    
    If you install from the web site, use default settings. Note that MAMPStack is installed in Applications and there is manager-osx application for controlling the services. By default Apache will listen in http://127.0.0.1:8080/. 
    
    Here it is assumed the installation directory is /Applications/mampstack-*, but adjust as necessary.
    
3. Copy httpd-vufind.conf from VuFind main directory to /Applications/mampstack-*/apache2/conf/extra
4. Modify the paths in httpd-vufind.conf to point to the VuFind installation directory.
5. If using a recent Apache version with mod_authz_core, add the following line to httpd-vufind.conf after the "AllowOverride All" line to avoid being blocked from the service:

        Require all granted

6. Modify /Applications/mampstack-*/apache2/conf/httpd.conf and add a line to the end of the file to include the vufind configuration:
        
        Include "/Applications/mampstack-*/apache2/conf/extra/httpd-vufind.conf"
        
7. Restart Apache e.g. using manager-osx
8. Open a terminal window and execute /Applications/mampstack-*/use_mampstack to setup the environment to use correct php etc. Note that the script does not alter your system, only the current session, so make sure to do the next steps in this terminal window.
9. VuFind installation script requires wget. You can install it using MacPorts, but it is easier to get a prebuilt binary from e.g. <http://www.techtach.org/wget-prebuilt-binary-for-mac-osx-lion>. Copy it to /Applications/mampstack-*/common/bin and mark it executable (command to use in terminal: chmod +x /Applications/mampstack-*/common/bin)
10. Copy config.ini.sample to config.ini in vufind/web/conf
11. Comment out unicode normalization from config.ini (requires php intl package which is complicated to install)
12. Execute VuFind installation script 'install' from the VuFind main directory
13. Configure VuFind as usual. 

## Oracle Connection

(Adapted from <https://vufind.org/wiki/installing_the_php_oci_driver_for_oracle>, <https://gist.github.com/gido/5237100>, <http://antistatique.net/blog/2013/03/25/install-php-oracle-oci-extension-11-2-on-mac-os-x-10-8/>, <http://unabletoremember.blogspot.fi/2013/03/mampstack-5322-0-and-oci8-oracle-on-osx.html>)

1. Install Xcode command line tools by running the following command in a terminal:
        
        xcode-select --install
        
    If the installation fails complaining that the software is currently not available from the software update server, here is a direct link for the download: <https://developer.apple.com/downloads/index.action?name=for%20Xcode%20->
        
2. Download MAC OS X x64 versions of Oracle InstantClient packages **basic** and **sdk** from <http://www.oracle.com/technetwork/database/features/instant-client/index.html> (click "See Instant Client downloads" and navigate from there on). 
3. Extract the packages to /usr/local. instantclient_11_2 directory will be created (adjust as necessary for newer versions).
4. Create symlinks so that the system can see the libraries and headers:
       
       ln -s /usr/local/instantclient_11_2/sdk/include/*.h /usr/local/include/
       ln -s /usr/local/instantclient_11_2/*.dylib /usr/local/lib/
       ln -s /usr/local/instantclient_11_2/*.dylib.11.1 /usr/local/lib/
       ln -s /usr/local/lib/libclntsh.dylib.11.1 /usr/local/lib/libclntsh.dylib
       ln -s /usr/local/instantclient_11_2/libclntsh.dylib.11.1 /usr/local/instantclient_11_2/libclntsh.dylib
       ln -s /usr/local/instantclient_11_2/libclntsh.dylib /usr/local/instantclient_11_2/libclntsh.so
              
5. Run MAMPStack's use_mampstack script
6. Enter the following commands to install oci8 support for PHP. When prompted for the installation of the instantclient use **instantclient,/usr/lib**

        cd /tmp
        pecl download oci8
        tar -xzf oci8-2.0.6.tgz
        cd oci8-2.0.6
        phpize
        ./configure --with-oci8=instantclient,/usr/local/instantclient_11_2
        make
        make install
        
    If the above commands fail with a perl error, upgrade to a new MAMPStack version (from App Store so that you get the updates) and try again.

    Add the newly created extension to the end of /Applications/mampstack-*/php/etc/php.ini:
    
        extension=oci8.so
    
7. Install PDO_OCI:

        mkdir /usr/local/instantclient_11_2/include
        mkdir /usr/local/instantclient_11_2/include/oracle
        mkdir /usr/local/instantclient_11_2/include/oracle/11.1
        mkdir /usr/local/instantclient_11_2/include/oracle/11.1/client
        ln -s /usr/local/instantclient_11_2/sdk/include/*.h /usr/local/instantclient_11_2/include/oracle/11.1/client/

        pecl download pdo_oci
        tar xvf PDO_OCI-1.0.tgz
        cd PDO_OCI-1.0
        
    We're not done yet. The PDO_OCI package doesn't recognize newer Oracle client versions, so replace config.m4 with [this version](<http://pastebin.com/20T49aHg>) before you continue. It contains changes described in the [VuFind wiki](https://vufind.org/wiki/installing_the_php_oci_driver_for_oracle) to allow configure to recognize newer Oracle client libraries. You also need to modify pdo_oci.c and replace any *function_entry* with *zend_function_entry*.
    
        phpize
        ./configure --with-pdo-oci=instantclient,/usr/local/instantclient_11_2,11.1
        make
        make install
        
    Again add the newly created extension to the end of /Applications/mampstack-*/php/etc/php.ini:
    
        extension=pdo_oci.so
        
8. Phew, it's done!