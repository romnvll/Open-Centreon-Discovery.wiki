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