* Make sure that mod_ssl support is installed in Apache. Install if necessary:

        yum install mod_ssl

* Apache ServerName probably needs to be manually set in /etc/httpd/conf/httpd.conf

* Add http://download.opensuse.org/repositories/security://shibboleth/CentOS_CentOS-6/security:shibboleth.repo to /etc/yum.repos.d:

        cd /etc/yum.repos.d
        wget http://download.opensuse.org/repositories/security://shibboleth/CentOS_CentOS-6/security:shibboleth.repo

* Install Shibboleth:

        yum install shibboleth

* For testing, create SSL Key and Certificate (otherwise obtain valid ones)
    * If you need to create test certificate and key, make sure crypto-utils is installed and use genkey to create the files. See http://www.centos.org/docs/5/html/Deployment_Guide-en-US/s1-httpd-secure-server.html for more information.
    * If you obtain the key from a certificate authority, make sure to request a key that is usable for both server and client use (client bit is set)

* Configure Shibboleth, restart servers etc.

* If SELinux is enforced, you'll encounter error "Cannot connect to shibd process, a site adminstrator should be notified." when trying to access Shibboleth-protected pages. After getting this error, do the following to allow Apache to connect to the Shibboleth daemon socket:

        yum install policycoreutils-python
        cd /etc/shibboleth
        grep httpd_t /var/log/audit/audit.log | grep shibboleth | audit2allow -M httpd_shibd
        semodule -i httpd_shibd.pp

* You may need to repeat the last two steps twice after another try in the browser to make it work.
