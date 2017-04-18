<!---PACKAGE:Magento--->
<!---DISTRO:SLES 12:2.0--->
<!---DISTRO:SLES 11:2.0--->
<!---DISTRO:RHEL 7.1:2.0--->
<!---DISTRO:RHEL 6.6:2.0--->
<!---DISTRO:Ubuntu 16.x:2.0--->

## Building Magento

The instructions provided below specify the steps to build Magento 2.1.5 on on IBM z Systems for following distributions:
*    RHEL (7.1, 7.2, 7.3)
*    SLES (12, 12 SP1, 12 SP2)
*    Ubuntu (16.04, 16.10)


_**General Notes:**_  
_i) The solution has been built utilizing MySQL as the database layer without any storage or cache storage extensions._  
_ii) When following the steps below please use a standard permission user unless otherwise specified._  
_iii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._  
_iv) For convenience `vi` has been used in the instructions below when editing files, replace with your desired editing program if required._  

## Step 1: Install dependencies 

 * RHEL (7.1, 7.2, 7.3)

    ```shell
    sudo yum install -y wget tar curl vim gcc make httpd-devel libxml2-devel.s390x libjpeg-devel libpng-devel curl-devel cronie openssh libicu-devel libxslt-devel.s390x libicu-devel.s390x gcc-c++.s390x openssl-devel.s390x openssl.s390x openssl-libs.s390 libcurl-devel.s390x
    ```
 * SLES (12, 12 SP1, 12 SP2) 
  
    ```shell
    sudo zypper install -y tar wget curl libjpeg8-devel libpng-devel curl-devel cronie openssh libicu-devel pkg-config libxslt-devel gcc-c++ cmake mariadb libmysqld-devel  apache2 apache2-devel  libmcrypt libmcrypt-devel
    ```
 * Ubuntu (16.04, 16.10) 
  
    ```shell
    sudo apt-get update 
    sudo apt-get install -y wget tar composer apache2 mysql-server php7.0-mysql  php7.0-curl php7.0-json php7.0-xsl php7.0-xml php7.0-mcrypt php7.0-mbstring php7.0-intl php7.0-zip php7.0-gd libapache2-mod-php7.0

    ```


 * ###  Other dependencies  
  
   * RHEL (7.1, 7.2, 7.3) and SLES 11 SP4
       
     * MySQL-5.7.17

       Please refer to the [MySQL server recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-MySQL) and
       install the MySQL Server into the default location.

       _**Note:** Magento requires that the MySQL environment be configured and initialized, which can be achieved by
       following steps **1, 2 and 3** in the optional post install setup and testing section of the recipe._

   * RHEL (7.1, 7.2, 7.3) and SLES (12, 12 SP1, 12 SP2)

     * PHP-7.0.12

       ```shell
       cd /<source_root>/
       wget http://www.php.net/distributions/php-7.0.12.tar.gz  
       tar xvzf php-7.0.12.tar.gz 	
       cd php-7.0.12
       ```

        * RHEL (7.1, 7.2, 7.3) and SLES (12 SP1, 12 SP2)
           ```shell
           ./configure --with-apxs2=/usr/bin/apxs --without-pcre-jit --with-openssl --enable-soap --with-libxml-dir=/usr/lib64 --with-mysqli --with-gd --with-jpeg-dir=/usr/include/jpeglib.h --with-png-dir --with-pdo_mysql  --with-curl  --with-mcrypt --enable-mbstring --enable-intl --enable-zip  --with-xsl
           ```
        * SLES 12
           ```shell
           ./configure --with-apxs2=/usr/bin/apxs2 --without-pcre-jit --with-openssl --enable-soap --with-libxml-dir=/usr/lib64 --with-mysqli --with-gd --with-jpeg-dir=/usr/include/jpeglib.h --with-png-dir --with-pdo_mysql  --with-curl  --with-mcrypt --enable-mbstring --enable-intl --enable-zip  --with-xsl
           ```

       ```shell
       make   
       sudo make install 
       sudo cp /home/test/php-7.0.12/php.ini-development /usr/local/php/php.ini 
       export PATH=$PATH:/usr/local/php/bin/
       php -v
       ```

     * composer
      
       ```shell
       cd /<source_root>/
       curl -sS https://getcomposer.org/installer | php
       sudo mv composer.phar /usr/local/bin/composer
       chmod +x /usr/local/bin/composer
       export PATH=$PATH:/usr/local/bin/
       composer -V
       ```
   * RHEL (7.1, 7.2, 7.3) only
       
     * libmcrypt-2.5.8
       
       ```shell
       cd /home/test
       wget http://sourceforge.net/projects/mcrypt/files/Libmcrypt/2.5.8/libmcrypt-2.5.8.tar.gz
       tar -xzvf libmcrypt-2.5.8.tar.gz
       cd libmcrypt-2.5.8
       ./configure
       make
       sudo make install
       export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib:$LD_LIBRARY_PATH
       ```

## Step 2: Update the configuration

 * RHEL (7.1, 7.2, 7.3)

     * Edit `/etc/httpd/conf/httpd.conf`

       ```diff
       @@ -149,7 +149,7 @@
            # It can be "All", "None", or any combination of the keywords:
            #   Options FileInfo AuthConfig Limit
            #
       -    AllowOverride None
       +    AllowOverride All

            #
            # Controls who can get stuff from this server.
       @@ -352,3 +352,9 @@
        #
        # Load config files in the "/etc/httpd/conf.d" directory, if any.
        IncludeOptional conf.d/*.conf
       + ServerName localhost
       + AddType application/x-httpd-php .php
       + <Directory />
       + DirectoryIndex index.php index.html
       + </Directory>
       + LoadModule php7_module        /usr/lib64/httpd/modules/libphp7.so
       ```
 * SLES (12, 12 SP1, 12 SP2)

     * Edit `/etc/apache2/httpd.conf`

       ```diff
       @@ -188,7 +188,7 @@
        </Files>

        # List of resources to look for when the client requests a directory
       -DirectoryIndex index.html index.html.var
       +DirectoryIndex index.html index.html.var index.php

        ### 'Main' server configuration #############################################
        #
       @@ -226,3 +226,18 @@
        #       putting its name into APACHE_CONF_INCLUDE_FILES in
        #       /etc/sysconfig/apache2 -- this will make system updates
        #       easier :)
       + ServerName localhost
       + AddType application/x-httpd-php .php
       + AddHandler cgi-script .cgi
       + <Directory />
       + DirectoryIndex index.php index.html index.var
       + </Directory>
       + LoadModule php7_module /usr/lib64/apache2/libphp7.so
       + Define DOCROOT "/srv/www/htdocs"
       + DocumentRoot "${DOCROOT}"
       +
       + <Directory "${DOCROOT}">
       +  Options Indexes FollowSymLinks
       +  AllowOverride all
       +  Require all granted
       +  </Directory>
       ```
     * Edit `/etc/apache2/default-server.conf`  
       
       ```diff
       @@ -21,11 +21,11 @@
               # for more information.
               # NOTE: For directories where RewriteRule is used, FollowSymLinks
               # or SymLinksIfOwnerMatch needs to be set in Options directive.
       -       Options None
       +       Options Indexes FollowSymLinks
               # AllowOverride controls what directives may be placed in .htaccess files.
               # It can be "All", "None", or any combination of the keywords:
               #   Options FileInfo AuthConfig Limit
       -       AllowOverride None
       +       AllowOverride All
               # Controls who can get stuff from this server.
               <IfModule !mod_access_compat.c>
                       Require all granted

       ```
     * Enable php, rewrite modules  
     
       ```shell
       sudo a2enmod rewrite
       sudo a2enmod php
       ```


 * Ubuntu (16.04, 16.10)

     * Edit `/etc/apache2/apache2.conf`

       ```diff
       @@ -219,3 +219,4 @@
        IncludeOptional sites-enabled/*.conf

        # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
       + ServerName localhost
       ```
     * Edit `/etc/apache2/sites-available/000-default.conf`  
       
       ```diff
       @@ -29,3 +29,6 @@
        </VirtualHost>

        # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
       + <Directory "/var/www/html">
       + AllowOverride  All
       + </Directory>
       ```
     * Enable Apache rewrite module  
     
       ```shell
       sudo a2enmod rewrite
       ```


## Step 3: Create magento database

 * Start MySQL service  

   _**Note:**_ For reference, click [here](http://dev.mysql.com/doc/refman/5.7/en/postinstallation.html) 

 * Create a database instance named `magento` with user name `magento` and grant privileges to `magento` user
      
     ```shell   
     GRANT ALL ON magento.* TO magento@localhost IDENTIFIED BY 'magento';
     ```
## Step 4: Install Magento CE

   To install Magento CE, refer to the [Magento getting started guide](http://devdocs.magento.com/guides/v2.1/install-gde/prereq/zip_install.html).
    
   _Notes:_  
   _i) If this Magento installation is for testing purposes then it is recommended that you also install the sample data - 
       running through the installation steps for Magento CE will both test the installation and setup Magento CE on your 
       system._  

#### References:
https://github.com/linux-on-ibm-z/docs/wiki/Building-MySQL  
http://devdocs.magento.com/guides/v2.1/install-gde/install-quick-ref.html  
http://devdocs.magento.com/guides/v2.1/install-gde/prereq/zip_install.html          
http://devdocs.magento.com/guides/v2.1/install-gde/trouble/tshoot_access-browser.html

