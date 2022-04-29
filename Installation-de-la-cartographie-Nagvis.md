<img src="https://user-images.githubusercontent.com/1440006/165948293-2065f2aa-d6ee-4b88-9cef-1c5943f966cf.png" alt="Nagvis" width="250"/>


## Installation des dépendances
```
yum install php-gd php-mbstring php-pdo graphviz graphviz-graphs perl-GraphViz graphviz-doc rsync wget git -y
```
## Téléchargement de nagvis
```
cd /usr/local/src
wget http://www.nagvis.org/share/nagvis-1.9.25.tar.gz
tar -xvzf nagvis-1.9.25.tar.gz
cd nagvis-1.9.25
```

## Installation de Nagvis
```
./install.sh -q -n /usr/sbin -p /usr/share/nagvis -u apache -g apache -w /opt/rh/httpd24/root/etc/httpd/conf.d -a y 
```

## Installation du backend Centreon

```
cd /usr/local/src
git clone https://github.com/centreon/centreon-nagvis-backend.git
mv centreon-nagvis-backend/GlobalBackendcentreonbroker.php /usr/share/nagvis/share/server/core/classes/
chown apache:apache /usr/share/nagvis/share/server/core/classes/GlobalBackendcentreonbroker.php
chmod 664 /usr/share/nagvis/share/server/core/classes/GlobalBackendcentreonbroker.php

```
## Configuration d'apache pour nagvis

```
vi /opt/rh/httpd24/root/etc/httpd/conf.d/nagvis.conf
```
```
# NagVis Apache2 sample configuration file
#
# ############################################################################# 
Alias /nagvis /usr/share/nagvis/share/ 
<LocationMatch ^/nagvis/(.*\.php(/.*)?)$>
   ProxyPassMatch fcgi://127.0.0.1:9043/usr/share/nagvis/share/$1 
</LocationMatch> 
ProxyTimeout 300 
<Directory "/usr/share/nagvis/share"> 
    DirectoryIndex index.php 
    Options Indexes 
    AllowOverride all 
Order allow,deny 
    Allow from all 
    Require all granted 
    <IfModule mod_php5.c> 
        php_admin_value engine Off 
    </IfModule> 
    AddType text/plain hbs

</Directory>
RedirectMatch ^/$ /nagvis

```
## Configuration php-fpm pour nagvis
```
[nagvis]
user = apache
group = apache
listen = 127.0.0.1:9043
listen.allowed_clients = 127.0.0.1
pm = ondemand
pm.max_children = 30
pm.process_idle_timeout = 10s
pm.max_requests = 500
rlimit_files = 4096
php_admin_value[error_log] = /var/opt/rh/rh-php73/log/php-fpm/nagvis-error.log
php_admin_flag[log_errors] = on
php_value[session.save_handler] = files
php_value[session.save_path]    = /var/opt/rh/rh-php73/lib/php/session
php_value[soap.wsdl_cache_dir]  = /var/opt/rh/rh-php73/lib/php/wsdlcache


```

## Ligne 887 Remplacer Mysql par mysqli
```
vi /usr/share/nagvis/share/server/core/classes/GlobalBackendcentreonbroker.php
```

## Redémarrage des serveur
```
systemctl restart httpd24-httpd
systemctl restart rh-php73-php-fpm

```

