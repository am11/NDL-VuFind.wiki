# VuFind with MAMPStack on Mac OS X

Before starting with MAMPStack, retrieve the VuFind code to a directory of your choice. It does not need to be in the MAMPStack directory. 

1. Download MAMPStack with PHP 5.3 (5.4 doesn't work with VuFind 1.x) from <http://bitnami.org/stack/mampstack>
2. Install MAMPStack with the default settings. Note that MAMPStack is installed in Applications and there is manager-osx application for controlling the services. By default Apache will listen in http://127.0.0.1:8080/. Here it is assumed the installation directory is mampstack-5.3.15-0.
3. Copy httpd-vufind.conf from VuFind main directory to /Applications/mampstack-5.3.15-0/apache2/conf/extra
4. Modify the paths in httpd-vufind.conf to point to the VuFind installation directory.
5. Modify /Applications/mampstack-5.3.15-0/apache2/conf/httpd.conf and add a line to the end of the file to include the vufind configuration:
        
        Include "/Applications/mampstack-5.3.15-0/apache2/conf/extra/httpd-vufind.conf"
        
6. Restart Apache e.g. using manager-osx
7. Open a terminal window and execute /Applications/mampstack-5.3.15-0/use_mampstack to setup the environment to use correct php etc. Note that the script does not alter your system, only the current session, so make sure to do the next steps in this terminal window.
8. VuFind installation script requires wget. You can install it using MacPorts, but it is easier to get a prebuilt binary from e.g. <http://www.techtach.org/wget-prebuilt-binary-for-mac-osx-lion>. Copy it to /Applications/mampstack-5.3.15-0/common/bin and mark it executable (command to use in terminal: chmod +x /Applications/mampstack-5.3.15-0/common/bin)
9. Copy config.ini.sample to config.ini in vufind/web/conf
10. Comment out unicode normalization from config.ini (requires php intl package which is complicated to install)
11. Execute VuFind installation script 'install' from the VuFind main directory
12. Configure VuFind as usual. 