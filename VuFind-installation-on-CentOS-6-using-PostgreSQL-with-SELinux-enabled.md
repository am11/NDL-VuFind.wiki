VuFind installation on CentOS 6 using PostgreSQL with SELinux enabled. Based on [Fedora instructions](http://vufind.org/wiki/installation_fedora).

    yum install httpd
    chkconfig httpd on
    service httpd start
    yum install postgresql postgresql-server
    chkconfig postgresql on
    service postgresql initdb
    service postgresql start
    yum install php php-devel php-pear php-ldap php-mysql php-xsl php-pspell php-gd php-mbstring 
    yum install php-pgsql
    yum install java-1.6.0-openjdk-devel

Install vufind files into /usr/local/vufind

    cd /usr/local/vufind/web
    chcon -R unconfined_u:object_r:httpd_sys_content_t:s0 *
    setsebool -P httpd_can_network_relay=1

    chmod 777 /usr/local/vufind/web/interface/compile
    chmod 777 /usr/local/vufind/web/interface/cache 
    chmod 777 /usr/local/vufind/web/images/covers/*
    chcon -R unconfined_u:object_r:httpd_sys_rw_content_t:s0 /usr/local/vufind/web/interface/compile
    chcon -R unconfined_u:object_r:httpd_sys_rw_content_t:s0 /usr/local/vufind/web/interface/cache
    chcon -R unconfined_u:object_r:httpd_sys_rw_content_t:s0 /usr/local/vufind/web/images/covers/*

    chcon system_u:object_r:httpd_config_t:s0 /usr/local/vufind/httpd-vufind.conf
    ln -s /usr/local/vufind/httpd-vufind.conf /etc/httpd/conf.d/httpd-vufind.conf
 
    service httpd restart

    yum install wget

Modify /usr/local/vufind/install and remove the part that creates the MySQL database. Run the install:

    cd /usr/local/vufind
    /usr/local/vufind/install
    chmod +x /usr/local/vufind/vufind.sh
    chmod +x /usr/local/vufind/import-marc.sh

    chcon -R unconfined_u:object_r:usr_t:s0 /usr/share/pear/Smarty/*
 
Create postgresql database:

    su - postgres
    cd /usr/local/vufind
    psql
    CREATE DATABASE vufind;
    CREATE USER vufind WITH PASSWORD 'verysecret';
    \i postgres.sql
    GRANT ALL PRIVILEGES ON DATABASE vufind TO vufind;
    GRANT ALL PRIVILEGES ON comments TO vufind;
    GRANT ALL PRIVILEGES ON resource TO vufind;
    GRANT ALL PRIVILEGES ON resource_tags TO vufind;
    GRANT ALL PRIVILEGES ON search TO vufind;
    GRANT ALL PRIVILEGES ON tags TO vufind;
    GRANT ALL PRIVILEGES ON "user" TO vufind;
    GRANT ALL PRIVILEGES ON user_list TO vufind;
    GRANT ALL PRIVILEGES ON user_resource TO vufind;
    GRANT ALL PRIVILEGES ON session TO vufind;
    GRANT ALL PRIVILEGES ON change_tracker TO vufind;
    GRANT ALL PRIVILEGES ON oai_resumption TO vufind;
    GRANT ALL PRIVILEGES ON search_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON comments_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON resource_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON resource_tags_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON search_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON tags_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON user_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON user_list_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON user_resource_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON session_id_seq TO vufind;
    GRANT ALL PRIVILEGES ON oai_resumption_id_seq TO vufind;
    \q

Edit /var/lib/pgsql/data/pg_hba.conf and enable md5 authentication for IPv4 and IPv6.

Edit web/conf/config.ini and change the Database section accordingly, e.g.

    database          = pgsql://vufind:verysecret@localhost/vufind

Make SELinux let the connection through:
 
    setsebool -P httpd_can_network_connect 1
    setsebool -P allow_user_postgresql_connect 1

Prerequisites for Oracle Client:

    yum install prelink make libaio

Also, run ldconfig before installing the PECL package.

N.B. oci8.so is installed in /usr/lib64/php/modules/ so update the extension installation commands accordingly.

Use "service httpd restart" instead of apachectl restart. 

oci8 installation isn't needed for Voyager connection, but pdo_oci is.

Install Oracle instant client according to the original instructions, but in step 3, enter this first (the important difference is .conf at the end):

    echo /opt/oracle/instantclient > /etc/ld.so.conf.d/oracle-instantclient.conf

Additionally for SELinux:

    chcon -t textrel_shlib_t /opt/oracle/instantclient/*.so

Then pdo_oci:

N.B. pdo_oci.so is installed in /usr/lib64/php/modules/ so update the extension installation commands accordingly.

Install RPM's

    ln -s /usr/lib/oracle/11.2/client64 /usr/lib/oracle/11.2/client
    ln -s /usr/include/oracle/11.2/client64  /usr/include/oracle/11.2/client

To make sure sending mail will work, set SELinux to let httpd use sendmail:

    setsebool -P httpd_can_sendmail 1