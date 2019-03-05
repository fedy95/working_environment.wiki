http://pecl.php.net/package/oci8 
sudo pecl install oci8-2.1.8 


No releases available for package "pecl.php.net/oci8" 

 --- 
Create a new folder to store Oracle Instant Client zip files on your server. 
Upload the Instant Clients files inside this folder. 
mkdir /opt/oracle 
Step 3 
Now we need to extract the files. 
cd /opt/oracle unzip instantclient-basic-linux.x64-12.1.0.2.0.zip unzip instantclient-sdk-linux.x64-12.1.0.2.0.zip 
Step 4 
Next, we need to create a symlink to Instant Client files. 
ln -s /opt/oracle/instantclient_12_1/libclntsh.so.12.1 /opt/oracle/instantclient_12_1/libclntsh.so 
ln -s /opt/oracle/instantclient_12_1/libocci.so.12.1 /opt/oracle/instantclient_12_1/libocci.so 
sudo apt-get install php-dev php-pear build-essential libaio1 
sudo pear config-set http_proxy http://proxy.ifmo.ru:3128/  
sudo pecl install oci8-1.4.10 
(instantclient,/opt/oracle/instantclient_12_1) 

sudo nano /etc/php/5.6/apache2/php.ini  
extension=oci8.so 
sudo nano /etc/php/5.6/fpm/php.ini  
extension=oci8.so 

 

sudo nano /etc/php/5.6/cli/php.ini  

extension=oci8.so 
sudo nano /etc/profile 
LD_LIBRARY_PATH=/opt/oracle/instantclient_12_2:$LD_LIBRARY_PATH 
PATH=/opt/oracle/instantclient_12_2:$PATH 
sudo service apache2 restart  



----
!!!!! https://serverfault.com/questions/911475/howto-install-oracle-oci8-instantclient-on-ubuntu-18-04 
///http://abunimage.blogspot.com/2016/12/php-pdo-oci-di-ubuntu-1604-dengan-php7.html  
https://www.oracle.com/technetwork/topics/linuxx86-64soft-092277.html 
http://download.oracle.com/otn/linux/instantclient/122010/instantclient-basic-linux.x64-12.2.0.1.0.zip 
http://download.oracle.com/otn/linux/instantclient/122010/instantclient-jdbc-linux.x64-12.2.0.1.0.zip 
http://download.oracle.com/otn/linux/instantclient/122010/instantclient-sqlplus-linux.x64-12.2.0.1.0.zip 
http://download.oracle.com/otn/linux/instantclient/122010/instantclient-sdk-linux.x64-12.2.0.1.0.zip 
http://download.oracle.com/otn/linux/instantclient/122010/instantclient-odbc-linux.x64-12.2.0.1.0-2.zip 
http://download.oracle.com/otn/linux/instantclient/122010/instantclient-tools-linux.x64-12.2.0.1.0.zip 
unzip instantclient-basic-linux.x64-12.2.0.1.0.zip 
unzip instantclient-jdbc-linux.x64-12.2.0.1.0.zip 
unzip instantclient-odbc-linux.x64-12.2.0.1.0-2.zip 
unzip instantclient-sdk-linux.x64-12.2.0.1.0.zip 
unzip instantclient-sqlplus-linux.x64-12.2.0.1.0.zip 
unzip instantclient-tools-linux.x64-12.2.0.1.0.zip 
sudo mkdir /opt/oracle 

sudo mv /home/fedorov/Work/_instantclient/instantclient_12_2/ /opt/oracle/instantclient_12_2 
(sudo mv /home/fedorov/Work/instantclient-linux.x64-12.2.0.1.0/instantclient_12_2/ /opt/oracle/instantclient_12_2 
sudo ln -s /opt/oracle/instantclient_12_2/libclntsh.so.12.1 /opt/oracle/instantclient_12_2/libclntsh.so 
sudo ln -s /opt/oracle/instantclient_12_2/libocci.so.12.1 /opt/oracle/instantclient_12_2/libocci.so 
sudo nano /etc/profile 
LD_LIBRARY_PATH=/opt/oracle/instantclient_12_2:$LD_LIBRARY_PATH 
PATH=/opt/oracle/instantclient_12_2:$PATH 

sudo nano /etc/ld.so.conf.d/oracle-instantclient (add) 
    /opt/oracle/instantclient_12_2  
  
sudo ldconfig 
sudo pear config-set http_proxy http://proxy.ifmo.ru:3128/ 
sudo pecl install oci8-2.1.8 
(if not install) sudo pecl install oci8 
cd /opt/oracle/instantclient_12_2/ 
sudo git clone -b PHP-7.2.3 https://github.com/php/php-src && cd php-src 
cd /opt/oracle/instantclient_12_2/php-src/ext/oci8 
sudo phpize 
sudo ./configure --with-oci8=instantclient,/opt/oracle/instantclient_12_2  
sudo make 
sudo make install 
cd /opt/oracle/instantclient_12_2/php-src/ext/pdo_oci  
sudo phpize 
sudo ./configure --with-pdo-oci=instantclient,/opt/oracle/instantclient_12_2,12.2 
sudo make 
sudo make install 
sudo nano /etc/php/7.2/cli/php.ini (add) 
    extension = oci8.so 
service php7.2-fpm restart 
sudo service apache2 restart 