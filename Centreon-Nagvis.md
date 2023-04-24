# Installation CES :

## Installation d'oracle linux 8

[https://yum.oracle.com/ISOS/OracleLinux/OL8/u7/x86\_64/OracleLinux-R8-U7-x86\_64-dvd.iso](https://yum.oracle.com/ISOS/OracleLinux/OL8/u7/x86_64/OracleLinux-R8-U7-x86_64-dvd.iso)

(Attention 11Go !)

Schéma réseau : 3 cartes réseaux

<img src="https://user-images.githubusercontent.com/1440006/233989239-3ca34547-9b2c-4637-b01a-e8985c10bba8.png" width="450">

![image](https://user-images.githubusercontent.com/1440006/233992983-0025493f-5226-4760-a653-8af7fd1f1be8.png)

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
###Prérequis
>Ouvrir une session SSH sur l’adresse réseau privé hôte

Installation de l’environnement : (en root)

Installation de mariaDb10.5
>:warning:Cette étape doit être impérativement réalisée.
>
>Vérifiez que cette commande se soit bien déroulée

```
curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup | sudo bash -s -- --os-type=rhel --os-version=8 --mariadb-server-version="mariadb-10.5"

```
## Installation de centreon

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
Admin@2022!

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

😃 Fin de configuration de Centreon
