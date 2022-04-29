# Scan de votre réseau en backGround
__le scan d'un réseau /16 peut être long, le scan de deux /16 peut être très long !__

### Open Centreon Discovery peut maintenant analyser votre réseau via une tache cron .

Pour activer le scan en arrière plan : Dans le fichier config.php, on passe la variable
```
$config['backGroundScanUse'] = true;

puis on ajoute les réseaux que l'on veut scruter ex :

$config['backGroundScan'][0] = array("network" => "192.168.4.0/24",
                                    "community"=>"public",
                                    "version"=>"2" );

$config['backGroundScan'][1] = array("network" => "192.168.14.0/24",
                                     "community"=>"public",
                                    "version"=>"2" );
```
On cron le fichier
```
cat /etc/cron.d/OpenCentreonDiscovery

*/5 * * * * apache /opt/rh/rh-php72/root/bin/php -q /usr/share/discovery/backGroundScan.php

5 * * * * root /opt/rh/rh-php72/root/bin/php /usr/share/discovery/backGroundScan.php

```
Ouvrir le fichier config.php
et, mettre la variable $config['backGroundScanUse'] à true

***

```
//activation du scan backGround pour les /16 et plus : true or false
$config['backGroundScanUse'] = true ;
//chemin de l'executable scanBackGround

$config['backGroundRoot'] = '/usr/share/discovery';



$config['backGroundScan'][0] = array("network" => "192.168.84.0/24",
                                    "community"=>"Votre Communauté",
                                    "version"=>"2" );

$config['backGroundScan'][1] = array("network" => "192.168.114.0/24",
                                     "community"=>"Votre Communauté"",
                                    "version"=>"2" );

$config['backGroundScan'][2] = array("network" => "192.168.98.0/24",
                                     "community"=>"Votre Communauté"",
                                   "version"=>"2" );
```
Pensez à incrémenter l'indice du tableau
$config['backGroundScan'][**2**]

***
Créer un fichier de cron :
``` 
vi /etc/cron.d/OpenCentreonDiscovery
```
son contenu : 
```
 */5  *  *  *  * apache /opt/rh/rh-php72/root/bin/php -q /usr/share/discovery/backGroundScan.php
```
Dans ce cas on lance la tache de découverte d'hôtes toutes les 5 minutes

___

Sur la page d'OpenCentreonDiscovery : 
![](https://user-images.githubusercontent.com/1440006/109009915-70473000-76af-11eb-9919-789282084c43.png)

Patientez que le premier cron se lance ...
Puis actualiser la page : 
![image](https://user-images.githubusercontent.com/1440006/109010167-c1efba80-76af-11eb-853d-634ec94aa233.png)

Le scan a détecté les machines non saisies !

Cliquez sur Go, et commencez l'import dans centreon :)
