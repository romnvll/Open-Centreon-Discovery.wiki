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

`nmcli con up enp0s3`
`nmcli con up enp0s8`
`nmcli con up enp0s9`






