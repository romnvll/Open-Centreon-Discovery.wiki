# Open Centreon Discovery
Projet de découverte automatique pour centreon testé sur CES 20.10.

Pour le moment, ce programme fonctionne uniquement pour une solution centreon CES avec plusieurs pollers

## Installation :

### prerequis

git

### mode opératoire


	cd /usr/share/

récupération du dépôt

	git clone https://github.com/romnvll/Open-Centreon-Discovery.git

**Modification apache pour CentOS**

créer le fichier /opt/rh/httpd24/root/etc/httpd/conf.d/discovery.conf :

	###########################################
	Alias /Open-Centreon-Discovery /usr/share/Open-Centreon-Discovery/
	<LocationMatch ^/Open-Centreon-Discovery/(.*\.php(/.*)?)$>
   		ProxyPassMatch fcgi://127.0.0.1:9044/usr/share/Open-Centreon-Discovery/$1 timeout=1800
	</LocationMatch>
	ProxyTimeout 300
	<Directory "/usr/share/Open-Centreon-Discovery">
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


	RedirectMatch ^/$ /Open-Centreon-Discovery
	###########################################
**Centreon 21.04**

Configuration de FPM création du fichier

/etc/opt/rh/rh-php74/php-fpm.d/discovery.conf

**Centreon 21.10**

/etc/php-fpm.d/discovery.conf
	
	[Open-Centreon-Discovery]
	user = apache
	group = apache
	listen = 127.0.0.1:9044
	listen.allowed_clients = 127.0.0.1
	pm = ondemand
	pm.max_children = 30
	pm.process_idle_timeout = 10s
	pm.max_requests = 500
	rlimit_files = 4096
	php_admin_value[error_log] = /var/opt/rh/rh-php74/log/php-fpm/discovery-error.log
	php_admin_flag[log_errors] = on
	php_value[session.save_handler] = files
	php_value[session.save_path]    = /var/opt/rh/rh-php74/lib/php/session
	php_value[soap.wsdl_cache_dir]  = /var/opt/rh/rh-php74/lib/php/wsdlcache
	

relancer apache et php
	
**Centreon 21.04**

	systemctl restart httpd24-httpd

	systemctl restart rh-php73-php-fpm

**Centreon 21.10**

	systemctl restart httpd24-httpd

	systemctl restart php-fpm

Configuration d'Open-Centreon-Discovery
`/usr/share/Open-Centreon-Discovery`
 `cp config.php.example config.php`



**Modification apache pour Debian**

créer le fichier /etc/apache2/conf-available/discovery.conf :

	###########################################
	Alias /discovery /usr/share/Open-Centreon-Discovery/
	<LocationMatch ^/discovery/(.*\.php(/.*)?)$>
   		ProxyPassMatch fcgi://127.0.0.1:9042/usr/share/Open-Centreon-Discovery/$1 timeout=1800
	</LocationMatch>
	ProxyTimeout 300
	<Directory "/usr/share/Open-Centreon-Discovery">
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


	RedirectMatch ^/$ /Open-Centreon-Discovery
	###########################################

adapter le port 904x en fonction de votre configuration, doit être identique à fpm

activer la configuration et relancer apache

	a2enconf Open-Centreon-Discovery
	systemctl reload apache2

Creation du fichier de configuration
	cp config.php.example config.php


Le fichier config.php devra contenir login/mdp de votre plateforme CES


## Scan de votre réseau en backGround ##
le scan d'un réseau /16 peut être long, le scan de deux /16 peut être très long !

Open Centreon Discovery peut maintenant analyser votre réseau via une tache cron .


**Pour activer le scan en arrière plan :**
Dans le fichier config.php, on passe la variable 
```
$config['backGroundScanUse'] = true;

```

puis on ajoute les réseaux que l'on veut scruter ex :

```
$config['backGroundScan'][0] = array("network" => "192.168.4.0/24",
                                    "community"=>"public",
                                    "version"=>"2" );

$config['backGroundScan'][1] = array("network" => "192.168.14.0/24",
                                     "community"=>"public",
                                    "version"=>"2" );
```

On cron le fichier 

cat /etc/cron.d/OpenCentreonDiscovery

 */30  *  *  *  * apache /opt/rh/rh-php73/root/bin/php -q /usr/share/Open-Centreon-Discovery/backGroundScan.php


Pour un scan toutes les 30 minutes




