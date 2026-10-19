<img src="https://user-images.githubusercontent.com/1440006/165948293-2065f2aa-d6ee-4b88-9cef-1c5943f966cf.png" alt="Nagvis" width="250"/>


## Installation des dépendances
```
yum install php-gd php-mbstring php-pdo graphviz graphviz-graphs perl-GraphViz graphviz-doc rsync wget git -y
```
## Téléchargement de nagvis
```
cd /usr/local/src
wget https://github.com/NagVis/nagvis/releases/download/nagvis-1.9.49/nagvis-1.9.49.tar.gz
tar -xvzf nagvis-1.9.49.tar.gz
cd nagvis-1.9.49
```

## Installation de Nagvis
```
./install.sh -q -n /usr/sbin -p /usr/share/nagvis -u apache -g apache -w /etc/httpd/conf.d -a y 
```

## Installation du backend Centreon

```
cd /usr/local/src
wget https://raw.githubusercontent.com/romnvll/Open-Centreon-Discovery/master/GlobalBackendcentreonbroker.php
mv GlobalBackendcentreonbroker.php /usr/share/nagvis/share/server/core/classes/
chown apache:apache /usr/share/nagvis/share/server/core/classes/GlobalBackendcentreonbroker.php
chmod 664 /usr/share/nagvis/share/server/core/classes/GlobalBackendcentreonbroker.php
```
## Configuration d'apache pour nagvis

```
vi /etc/httpd/conf.d/nagvis.conf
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
vi /etc/php-fpm.d/nagvis.conf
```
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
php_admin_value[error_log] = /var/log/php-fpm/nagvis-error.log
php_admin_flag[log_errors] = on
php_value[session.save_handler] = files
php_value[session.save_path]    = /var/lib/php/session
php_value[soap.wsdl_cache_dir]  = /var/lib/php/wsdlcache
```
```
systemctl edit php-fpm
### Editing /etc/systemd/system/php-fpm.service.d/override.conf
### Anything between here and the comment below will become the new contents of the file

[Service]
LimitNOFILE=4096
ProtectSystem=true
ReadWritePaths=/usr/share/nagvis/var/tmpl/compile/
ReadWritePaths=/usr/share/nagvis/var/tmpl/cache/
ReadWritePaths=/usr/share/nagvis/var/
ReadWritePaths=/usr/share/nagvis/etc/

```

## Redémarrage des serveur
```
systemctl restart httpd
systemctl restart php-fpm
systemctl daemon-reload

```
## Configuration de nagvis
Sauvegardez le fichier /usr/share/nagvis/etc/nagvis.ini.php puis effacez le ( et pas l'inverse )
```
cp /usr/share/nagvis/etc/nagvis.ini.php /usr/share/nagvis/etc/nagvis.ini.php.old

```
Effacez le, editez le
```
> /usr/share/nagvis/etc/nagvis.ini.php
 nano /usr/share/nagvis/etc/nagvis.ini.php
```
Contenu du fichier :
```
; At delivery everything here is commented out. The default values are set in the NagVis code.

; You can make your changes here, they'll overwrite the default settings.

[global]

authmodule="CoreAuthModSQLite" 
authorisationmodule="CoreAuthorisationModSQLite" 
dateformat="Y-m-d H:i:s" 
file_group="apache" 
file_mode="660" 
language_detection="user,session,browser,config" 
language="en_US" 
refreshtime=60 
sesscookiedomain="auto-detect" 
sesscookiepath="/" 
sesscookieduration="86400" 
startmodule="Overview" 
startaction="view"


[paths] 

htmlbase="/nagvis" 
htmlcgi="/centreon" 

[defaults] 
backend="centreonbroker" 
backgroundcolor="#ffffff" 
contextmenu=1 
contexttemplate="default" 
event_on_load=0 
event_repeat_interval=0 
event_repeat_duration=-1 
eventbackground=0 
eventhighlight=1 
eventhighlightduration=30000 
eventhighlightinterval=500 
eventlog=0 
eventloghidden="1" 
eventscroll=1 
headermenu="1" 
headertemplate="default" 
hovermenu=1 
hovertemplate="default" 
hoverdelay=0 
hoverchildsshow=1 
hoverchildslimit="10" 
hoverchildsorder="asc" 
hoverchildssort="s" 
icons="std_medium" 
onlyhardstates=0 
recognizeservices=1 
showinlists=1 
showinmultisite=1 
urltarget="_parent" 
hosturl="[htmlcgi]/main.php?p=20201&o=svc&host_search=[host_name]&search=&poller=&hostgroup=&output_search=" 
serviceurl="[htmlcgi]/main.php?p=20201&o=svcd&host_name=[host_name]&service_description=[service_description]&poller=&hostgroup=&output_search=" 
mapurl="[htmlcgi]/main.php?p=243&map=[map_name]" 
view_template="default" 
label_show=1 
 [index] 
backgroundcolor=#ffffff 
headermenu="1" 
headertemplate="default" 
showmaps=1 
showrotations=1 
showmapthumbs=0 
 [automap] 
 [wui]

maplocktime=5 

grid_show=0 
grid_color="#D5DCEF" 
grid_steps=32 
[worker] 
interval=10 
updateobjectstates=30 
[backend_centreonbroker] 
backendtype="centreonbroker" 
statushost="" 
dbhost="localhost" 
dbport=3306 
dbname="centreon_storage" 
dbuser="centreon" 
dbpass="d*e1*AR6Q2!?vEt8" 
dbinstancename="default"

htmlcgi="/centreon" 
[states]

```
## Installation de RawNumber.
Petit gadget permettant d’afficher un chiffre dans nagvis.

```
yum install wget unzip
cd /usr/share/nagvis/share/userfiles/gadgets/
wget https://cwispy.com/wp-content/uploads/2014/09/rawNumbers.zip
unzip rawNumbers.zip
```

