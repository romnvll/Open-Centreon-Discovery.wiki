# Installation CES :
## Schéma réseau : 3 cartes réseaux

![image](https://github.com/romnvll/Open-Centreon-Discovery/assets/1440006/858866f8-0ea7-4391-8876-2d91910ded3c)

## Installation Almalinux 8
AlmaLinux est un système d'exploitation Linux open source et gratuit, qui est un fork de CentOS. Il a été développé en réponse à la décision de Red Hat de changer la direction de CentOS, passant de CentOS Linux, une distribution en aval de Red Hat Enterprise Linux (RHEL), à CentOS Stream, qui se situe en amont (c'est-à-dire, servant de base de développement pour la future version de RHEL).

### Voici quelques points clés concernant AlmaLinux :

Origine : AlmaLinux a été lancé par CloudLinux Inc. en réponse au changement de stratégie pour CentOS. Il vise à fournir une alternative directe à CentOS Linux.

1. Compatibilité avec RHEL : Tout comme CentOS, AlmaLinux est conçu pour être binairiquement compatible avec RHEL. Cela signifie que les logiciels et applications conçus pour RHEL devraient fonctionner de la même manière sur AlmaLinux.
1. Communauté et Entreprise : AlmaLinux est soutenu par la communauté et également par CloudLinux, ce qui garantit un certain niveau de stabilité et de soutien professionnel. CloudLinux Inc. a promis de soutenir et de financer le développement d'AlmaLinux pour maintenir sa gratuité et sa disponibilité.

1. Utilisation : AlmaLinux est adapté pour les serveurs, les centres de données et les environnements cloud. Il est particulièrement pertinent pour ceux qui utilisaient CentOS et qui cherchent une alternative stable et à long terme.

1. Cycle de Vie : Comme RHEL, AlmaLinux a un cycle de vie étendu, ce qui le rend approprié pour les entreprises et les applications où la stabilité et la longévité sont essentielles.




https://repo.almalinux.org/almalinux/9.3/isos/x86_64/AlmaLinux-9.3-x86_64-minimal.iso




![image](https://github.com/romnvll/Open-Centreon-Discovery/assets/1440006/b8f6d60d-0b95-4db3-956d-079de42967b1)






![image](https://user-images.githubusercontent.com/1440006/233993005-28d6d795-e12d-4964-8db3-2f9a7aad530a.png)
![image](https://user-images.githubusercontent.com/1440006/233993102-0fe5e5a8-ee49-4fd8-9f2b-213d14eea282.png)
![image](https://user-images.githubusercontent.com/1440006/233993200-820701d7-2e24-4c09-b9ab-b719a8e915a9.png)



![image](https://user-images.githubusercontent.com/1440006/233993281-f0d827ab-4056-4ab3-9c54-701224f854f4.png)
![image](https://user-images.githubusercontent.com/1440006/233993344-f7b4d002-c8a3-4efe-9b19-01dce12946d4.png)
![image](https://user-images.githubusercontent.com/1440006/233993407-5a2bc2ad-e890-41c3-8075-e924a78ab081.png)

***

Mettre root comme mot de passe (ou un mot de passe que vous êtes capable de retenir ;))

Puis « Commencer l’installation »

***

![image](https://user-images.githubusercontent.com/1440006/233993791-ccca3ff2-f6b7-4b5d-828d-57644b9ba3ef.png)

Activez vos cartes réseaux :

Connectez-vous en root puis :
```
nmcli con up enp0s3

nmcli con up enp0s8

nmcli con up enp0s9
```

## Installation de Centreon
### Prérequis
>Ouvrir une session SSH sur l’adresse réseau privé hôte

Installation de l’environnement : (en root)

Installation de mariaDb10.5
>:warning:Cette étape doit être impérativement réalisée.
>
>Vérifiez que cette commande se soit bien déroulée

```
curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup | sudo bash -s -- --os-type=rhel --os-version=8 --mariadb-server-version="mariadb-10.5"

```


```
curl -L -s https://raw.githubusercontent.com/centreon/centreon/22.10.x/centreon/unattended.sh | sh
```

Puis, aller prendre un café :coffee:

- Relever l’adresse IP du serveur Centreon.
- Taper cette adresse dans un navigateur de votre machine physique 

![image](https://user-images.githubusercontent.com/1440006/234000046-9be2a5cf-4eea-48b7-8c57-0debeddacf94.png)
![image](https://user-images.githubusercontent.com/1440006/234000075-b4d10290-9d06-4d60-a83f-9789926ac308.png)
![image](https://user-images.githubusercontent.com/1440006/234000118-e17b6f13-ba5b-4277-b580-9b969442732f.png)
![image](https://user-images.githubusercontent.com/1440006/234000132-e0ba648d-5f84-405c-b529-090c89172ca7.png)
>Mdp : Admin@2022!! (ou un mot de passe que vous pouvez retenir !)
![image](https://user-images.githubusercontent.com/1440006/234000315-44121599-427f-41c2-9158-687e300bfe76.png)

Le mot de passe se trouve dans le fichier :
```
/etc/centreon/generated.tobesecured
```

:notebook:
>cat /etc/centreon/generated.tobesecured
>
>[root@localhost ~]# cat /etc/centreon/generated.tobesecured
>
>Random password generated for user [MariaDB user : root] is [4f?uo0Y@V5l8Z?*R]

Le mot de passe est dans mon cas 4f?uo0Y@V5l8Z?*R

![image](https://user-images.githubusercontent.com/1440006/234001266-dc746eac-8593-49c0-9d42-e1d7a47e9274.png)

Database user password :  centreon ⚠️ (très important pour la suite !).

![image](https://user-images.githubusercontent.com/1440006/234002095-9f7354fc-f567-46aa-80df-30a04bc9b047.png)

![image](https://user-images.githubusercontent.com/1440006/234002178-16f6d7d4-e0bc-4522-95ee-0b3e19cc4ee7.png)

![image](https://user-images.githubusercontent.com/1440006/234002225-05716015-f230-408b-8545-b4eaa78be154.png)

![image](https://user-images.githubusercontent.com/1440006/234002268-edea856a-d75a-430b-a109-57b807f29431.png)

admin
Admin@2022!!

Configuration :arrow_right: Pollers :arrow_right: Pollers

![image](https://user-images.githubusercontent.com/1440006/234002634-0961b707-9968-4fe3-880b-c0ca279cb7a7.png)


> On relance les services
```
systemctl start cbd

systemctl start gorgoned

systemctl start centreontrapd
```

>Puis il faut lancer ces services au démarrage
```
systemctl enable centreontrapd

systemctl enable cbd

systemctl enable centengine

systemctl enable centreon

systemctl enable gorgoned
```
```
chown apache:centreon-engine /etc/centreon-engine/*.cfg
chown apache:centreon-broker /etc/centreon-broker/*.json
```

😃 Fin de configuration de Centreon

## Découverte des plugins centreon
### Qu’est-ce qu’un plugin ?
>Les plugins sont des programmes compilés ou des scripts (Perl, shell, etc..) qui peuvent être exécutés en ligne de commande pour tester l'état d'un hôte ou d'un service. Centreon utilise le résultat des plugins pour déterminer le statut actuel des hôtes ou services sur le réseau. Vous ne pouvez pas vous passer des plugins. Centreon est inutile sans eux.

### Installation des plugins
> Installation des prérequis
```
yum install git perl net-snmp-perl perl-XML-LibXML perl-JSON perl-libwww-perl perl-XML-XPath perl-Net-Telnet perl-Net-DNS perl-DBI perl-DBD-MySQL perl-DBD-Pg wget gcc cpan -y
cpan -i Convert::Binary::C
perl -MCPAN -e "install Date::Manip"

```
>Clonage des plugins depuis le git
```
cd /usr/lib/centreon/plugins
git clone https://github.com/centreon/centreon-plugins.git
cd centreon-plugins/src
chmod +x centreon_plugins.pl
```

## Découverte des plugins simples

Rendez-vous dans le répertoire /usr/lib64/nagios/plugins/

```
cd /usr/lib64/nagios/plugins/
```
Lancer le programme  check_icmp
```
./check_icmp --help
```
La commande vous retourne alors la syntaxe à utiliser

![image](https://user-images.githubusercontent.com/1440006/234005347-ab8b500f-09dc-4030-990f-97584aa9875b.png)

-w signifie warning (seuil warning)

-c signifie critical (seuil critique)
Dans un réseau local, on estime que la valeur RTA (Round Trip Average, le temps de réponse à la commande ping) ne doit pas dépasser 10 ms. 

:pencil2: Exécuter cette commande vers un hôte de la salle en indiquant un seuil warning à 10 ms et critique à 30 ms, et un taux de perte de paquet à 80 % pour warning et 100 % pour le critique.

>Maintenant, voyons de plus près les commandes liées au protocole SNMP.
>
>Exemple avec la récupération de la mémoire d’un os linux
```
cd /usr/lib/centreon/plugins/centreon-plugins/src
./centreon_plugins.pl --list-plugin |grep snmp
```
Cette commande vous retourne la liste des plugins dans la catégorie protocole 
Voici le retour :

![image](https://user-images.githubusercontent.com/1440006/234006608-39c67df2-d48d-4b2a-a8e9-19d8d786f0bf.png)

Le plugin se nomme os::linux::snmp::plugin

Pour savoir comment l’utiliser, on va lister ce que ce plugin est capable de faire, on va lister ses modes
```
./centreon_plugins.pl --plugin os::linux::snmp::plugin --list-mode
```

L’argument list-mode affiche les possibilités offertes par le plugin

![image](https://user-images.githubusercontent.com/1440006/234007405-b1bd81a1-8f1b-47ed-93d6-5d848a0079b4.png)

Dans le cas de nos équipements, le mode qui peut nous intéresser, c’est **memory**

La commande commence à prendre forme 
```
./centreon_plugins.pl --plugin --plugin os::linux::snmp::plugin --mode memory
```
**Mais c’est encore insuffisant !!!**
Il nous manque :

- L’adresse ip de notre équipement

- La communauté

- Une valeur warning

- Une valeur critique

Ces arguments sont disponibles avec l’option --help

```
./centreon_plugins.pl --plugin os::linux::snmp::plugin --mode memory --help
```
Voici un extrait du retour de la commande 
![image](https://user-images.githubusercontent.com/1440006/234008490-51f00d7a-a430-43dd-98b7-f0dad58a30af.png)

La commande finale ressemble maintenant à :

```
./centreon_plugins.pl --plugin os::linux::snmp::plugin --mode memory --hostname xxx.xxx.xx.x --snmp-community public --warning-usage-prct 20 --critical-usage-prct 30
```
Cet exemple retourne la mémoire utilisée en %
Donc affiche :

- warning si la mémoire utilisée est supérieur à 20% 
- critical si la mémoire utilisée est supérieur à 30%

## Configuration des commandes centreon

>Une commande est la définition d’une ligne de commande qui utilise un plugin afin de réaliser une action. 
>
>Il est possible d’exécuter cette commande en précisant des arguments.

Il existe deux types de commandes :

- Les commandes de vérification sont utilisées par les ordonnanceurs afin de vérifier le statut d’un hôte ou d’un service.
- Les commandes de notification sont utilisées par les ordonnanceurs pour alerter les contacts (via mail, SMS...). 

## Configuration d’une commande de vérification d’état d’hôte dans centreon

Une commande de vérification d’état d’hôte, permet de définir l’état d’un hôte.

*Est-ce que mon serveur est UP ou DOWN ?*

Configuration ➡️  commande ➡️ checks ➡️ Add a Command
![image](https://user-images.githubusercontent.com/1440006/234012092-ba45b249-fc71-4f72-b1c1-2a2aefc2fbe5.png)

Zoom sur Le champ « Command Line » :
```
$USER1$/check_icmp -H $HOSTADDRESS$ -w 3000.0,80% -c 5000.0,100% -p 1
```

save ...

## Configuration d'un hôte sous Centreon

![image](https://user-images.githubusercontent.com/1440006/234012781-d8efd26c-7c8c-4672-8af6-1604ca1883ae.png)

## Configuration des services sous Centreon
Modifier la MACRO Expression en :

![image](https://user-images.githubusercontent.com/1440006/234015811-aa7b35b4-5bb5-43a8-8c83-f51de991c19b.png)
```
/usr/lib/centreon/plugins/centreon-plugins/src
```
⚠️ ⚠️ TRES IMPORTANT ⚠️ ⚠️ 

>Pensez à créer les commandes avant de configurer vos services !
>
>(Rappel : une commande = plugin + arguments)
>
>Exemple de commande pour la supervision du CPU d’un serveur linux

>exemples :
Monitorer le disque C d’un serveur windows
```
./centreon_plugins.pl --plugin os::windows::snmp::plugin --mode storage --hostname [IP] --name --storage='C' --regexp --warning-usage 80 --critical-usage 90
```
Monitoring de l’uptime
```
./centreon_plugins.pl --plugin os::windows::snmp::plugin --mode uptime --hostname [IP]
```

Monitoring de l’espace / sur linux
```
./centreon_plugins.pl --plugin os::linux::snmp::plugin --mode storage --hostname [IP] --name --storage=/ 
```

Monitoring de la mémoire Windows
```
./centreon_plugins.pl --plugin os::windows::snmp::plugin --mode memory --hostname [IP] --warning-memory 20 --critical-memory 90
```

Passons maintenant à la création de la commande dans centreon :

Déclarations du chemin des plugins :

Configuration ➡️ pollers ➡️ Resources

![image](https://user-images.githubusercontent.com/1440006/234014396-74c93236-84d4-426c-98c2-b48f8c65251e.png)

Déclaration des commandes sous centreon

![image](https://user-images.githubusercontent.com/1440006/234015885-5408b0b9-ca7a-403c-88ae-0e143fd65f90.png)

### Commandes linux 

>Nom de la commande : check-os-linux-snmp-cpu
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin os::linux::snmp::plugin --mode cpu --hostname $HOSTADDRESS$ --snmp-community $_HOSTSNMPCOMMUNITY$ --snmp-version $_HOSTSNMPVERSION$ --warning-average $_SERVICEWARNING$ --critical-average $_SERVICECRITICAL$
```
>Nom de la commande : check-os-linux-snmp-memory
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::linux::snmp::plugin --mode=memory --warning-usage=$_SERVICEWARNING$ --critical-usage=$_SERVICECRITICAL$ $_HOSTOPTIONV3$ $_SERVICEOPTION$ --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$
```
>Nom de la commande : check-os-linux-snmp-storage
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::linux::snmp::plugin --mode=storage --storage=$_SERVICEDISKNAME$ --name --regexp --warning-usage=$_SERVICEWARNING$ --critical-usage=$_SERVICECRITICAL$ $_HOSTOPTIONV3$ $_SERVICEOPTION$ --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$
```
 
>Nom de la commande : check-os-linux-snmp-uptime
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::linux::snmp::plugin --mode=uptime --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$
```
>Nom de la commande : check-os-linux-snmp-process
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::linux::snmp::plugin --mode=processcount  --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$ --snmp-version=$_HOSTSNMPVERSION$ --process-name $_SERVICEPROCESSLIST$ --critical='$_SERVICECRITICALNUMBER$:' --regexp-name –verbose
```
>MACRO (SERVICE) PROCESSLIST : 'ssh|snmpd|bind'
>
>MACRO (SERVICE) CRITICALNUMBER : Nombre de process a surveiller de la liste exemple : 3

### Commandes Windows 
> Nom de la commande : check-os-windows-snmp-cpu
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::windows::snmp::plugin --mode=cpu --warning-average=$_SERVICEWARNING$ --critical-average=$_SERVICECRITICAL$  --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$
```
>Nom de la commande : check-os-windows-snmp-memory
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::windows::snmp::plugin --mode=memory --warning-memory=$_SERVICEWARNING$ --critical-memory=$_SERVICECRITICAL$ --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$ --snmp-force-getnext
```
>Nom de la commande : check-os-windows-snmp-process
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::windows::snmp::plugin --mode=processcount  --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$ --snmp-version=$_HOSTSNMPVERSION$ --process-name $_SERVICEPROCESSLIST$ --critical='$_SERVICECRITICALNUMBER$:' --regexp-name –verbose
```

>Description des macros
>
>MACRO (SERVICE) PROCESSLIST : 'RTCSrv.exe|MRASSvc.exe|MediaRelaySvc.exe'
>
>MACRO (SERVICE) CRITICALNUMBER : Nombre de process à surveiller de la liste exemple : 3

>Nom de la commande : check-os-windows-snmp-storage
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::windows::snmp::plugin --mode=storage --storage=$_SERVICEDISKNAME$ --name --regexp --warning-usage=$_SERVICEWARNING$ --critical-usage=$_SERVICECRITICAL$ $_HOSTOPTIONV3$ $_SERVICEOPTION$ --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$
```
>Description des macros
>
>MACRO (SERVICE) DISKNAME : '^C'
>
>MACRO (SERVICE) WARNING : 80
>
>MACRO (SERVICE) CRITICAL : 90
>
 
>Nom de la commande : check-os-windows-snmp-swap
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=os::windows::snmp::plugin --mode=swap --warning=$_SERVICEWARNING$ --critical=$_SERVICECRITICAL$  --host=$HOSTADDRESS$ --snmp-version=$_HOSTSNMPVERSION$ --snmp-community=$_HOSTSNMPCOMMUNITY$ --snmp-force-getnext
```
>Nom de la commande : check-os-windows-snmp-traffic
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin os::windows::snmp::plugin --mode interfaces --hostname $HOSTADDRESS$ --interface=$_HOSTIFNAME$ --name  --warning-out-traffic=$_HOSTWARNINGOUTRAFF$ --warning-in-traffic=$_HOSTWARNINGINRAFF$ --critical-out-traffic=$_HOSTCRTITICALOUTRAFF$ --critical-in-traffic=$_HOSTCRTITICALINTRAFF$ --oid-filter=ifDesc --oid-display=ifDesc --add-traffic
```
>Description des macros
>
>MACRO (HOST) IFNAME : 'Adaptateur Ethernet vmxnet3'
>
>MACRO (HOST) WARNINGOUTRAFF : Seuil Warning out traf en % ex : 80%
>
>MACRO (HOST) WARNINGINRAFF : Seuil Warning in traf en % ex : 80%
>
>MACRO (HOST) CRTITICALOUTRAFF : Seuil Critical out traf en % ex : 90%
>
>MACRO (HOST) CRTITICALINTRAFF : Seuil Critical in traf en % ex : 90%

### Commande de la Sonde :
> Nom de la commande : check-apps-temp-akcp
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin hardware::sensors::akcp::snmp::plugin --mode sensors --hostname $HOSTADDRESS$ --snmp-community $_HOSTSNMPCOMMUNITY$ --snmp-version $_HOSTSNMPVERSION$  --warning='temperature,.*,$_SERVICETEMPWARNING$'  --critical='temperature,.*,$_SERVICETEMPCRITICAL$' --component 'temperature' –-verbose
```


## Serveur Web :
>Nom de la commande : check-apps-web-string-present
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin apps::protocols::http::plugin --mode=expected-content --hostname=$HOSTADDRESS$ --expected-string="$_SERVICESTRING$"  --urlpath='$_SERVICEURLPATH$'  --ssl-opt="SSL_verify_mode=SSL_VERIFY_NONE"
```
>Description des macros
>
>MACRO (SERVICE) STRING : Exemple : Entrez
>
>MACRO (SERVICE) URLPATH : Exemple : /monsite

>Nom de la commande : check-apps-web-http-response
```
$CENTREONPLUGINS$/centreon_plugins.pl --plugin=apps::protocols::http::plugin --mode=response --hostname=$HOSTADDRESS$ --filter-perfdata=time  --ssl-opt="SSL_verify_mode => SSL_VERIFY_NONE"
```

## Création des modèles de service 
Maintenant que vous avez créé votre commande de vérification de service, nous allons configurer un service à superviser.

Configuration ➡️  Service ➡️  modèles

> Modèles de services Windows
- stpl-os-windows-snmp-cpu (alias CPU)
- stpl-os-windows-snmp-memory (Alias Memory)
- stpl-os-windows-snmp-process
- stpl-os-windows-snmp-storage-C
- stpl-os-windows-snmp-swap
- stpl-os-windows-snmp-trafic
- stpl-os-windows-snmp-uptime

> Modèles de services Linux

- stpl-os-linux-snmp-cpu (alias CPU)
- stpl-os-linux-snmp-memory (alias memory)
- stpl-os-linux-snmp-process
- stpl-os-linux-snmp-storage-/
- stpl-os-linux-snmp-swap
- stpl-os-linux-snmp-uptime

> Modèle service Web

- stpl-apps-web-http-response



> Modèle de service sonde de température

 -stpl-os-akcp-temp
 

> Création des modèles d’hôte
>
> Et lier les modèles de services

- htpl-os-windows-server 
- htpl-os-Linux-server
- htpl-os-akcp-sonde
- htpl-apps-http-server

>La différence entre un template OS et apps :
>
>L’os aura besoin d’être pingé, pas le APPS.


 [Cartographie Nagvis](https://github.com/romnvll/Open-Centreon-Discovery/wiki/Installation-de-la-cartographie-Nagvis-Centreon-22.X)


