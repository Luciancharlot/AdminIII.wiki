# 1. Changer le Hostname et le nom iqn de l'ESXi
<details>
<summary style="cursor: pointer; list-style-type: none;">1.1 Activation du protocole SSH dans la machine hôte ESXi</summary>
Pour accéder à la machine hôte de notre interface ESXi en SSH, nous devons d'abord activer le protocole.  
Pour ce faire, il faut aller dans l'onglet "Gérer" dans notre interface ESXi. Dans l'onglet "Services" on aura une liste reprenant les différents services disponibles. Il faudra activer le service "TSM-SSH".

***

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/6b8123bb-a71e-4ce9-9d9d-e771c91c2c4b)  

***

Une fois fait, on pourra s'y connecter via le CMD de notre machine personnelle en utilisant la commande "ssh root@172.31.203.34".  
  
*** 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/3262263b-c7d6-4695-abc6-4b7c6d2ac248)

***

</details>
<details><summary style="cursor: pointer; list-style-type: none;">1.2 Changer le Hostname et le nom iqn de l'ESXi.</summary>
Une fois connecté par SSH à notre machine hôte, il suffira pour changer le Hostname de rentrer la commande "esxcli  system hostname set --host=esx341".  

***

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/6e38ec38-1538-435c-a8d6-af284d0475fa)

***
Pour changer le nom iqn, on tapera la commande "esxcli iscsi adapter set -A vmhba64 -n iqn.1998-01.com.vmware:esx341:1013172761:64".

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/40a40f61-560e-419f-8868-cf8bdfc7969a)


</details> 
<details><summary style="cursor: pointer; list-style-type: none;">1.3 /!\ DESACTIVER le service SSH après utilisation!</summary>
Une fois les modifications faites, il faudra désactiver le service SSH! Pour ce faire il suffit de refaire le point 1.1, mais pour cette fois ci, le désactiver.
</details>

# 2. Mise en place de la VM.
<details>
<summary style="cursor: pointer; list-style-type: none;">2.1 Configuration du bon VLAN ID.</summary>
Pour ce faire, il faut aller dans la catégorie "Mise en réseau" de notre interface ESXi. Dans l'onglet "Groupes de ports", on va prendre celui qui s'appelle "VMs" et on va modifier l'ID du VLAN (250 de base) par celui qui correspond à notre ESXi. Il faudra pour se faire simplement aller dans "Modifier les paramètres".  

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/f7ecdab7-e1a1-4097-a8ba-68bee4ca0883)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/b8a68f07-c3b6-48ab-af14-005c6678f3cc)

***
Par après, dans l'onglet "NIC VMKernel", il faut modifier celui attaché au Groupe de ports "SAN". On lui attribuera une IPv4 Statique qui sera celle attribué. Dans notre cas c'est 10.0.3.34.

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/b334b153-3291-4595-85b3-026fbcf5a004)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/56a82f05-4164-43ee-bc23-ffa5fd91779f)

***
</details>

<details><summary style="cursor: pointer; list-style-type: none;">2.2 Création d'un espace de stockage.</summary>
Il faudra, avant de créer les VMs, faire un espace de stockage (datastore) pour stocker les fichiers de configuration et les fichiers de disques des machines.
Pour cette configuration, nous allons travailler avec un SAN distant (piloté par un OS TrueNAS). Notre ESXi y accèdera via le protocole iSCSI.
Dans l'onglet "Adaptateurs" de la catégorie "Stockage", vous trouverez un adaptateur iSCSI.

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/250f1d7f-7e72-4be7-a8d1-0312c2fa024c)

***
Il faut changer l'Authentification CHAP pour "Utiliser CHAP", le login sera l'ID de notre groupe et le mot de passe sera ...

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/509e716f-e1ef-4d25-b7d6-cb8ef5aa14e4)
***
Dans les cibles dynamiques, il faut le changer pour qu'il pointe vers l'adresse IP du TrueNAS. Il s'agit de l'IP .1 du subnet de l'ESXi SAN IP (donc 10.0.3.1).

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/2316e474-2968-4767-bf40-d499107c7578)
***
On créer ensuite, en allant dans l'onglet "Banques de données", une nouvelle banque de données qui sera sur l'espace de stockage du TrueNAS. On y attribuera l'entièreté du stockage du TrueNAS (150go).

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/2bde30af-0203-4052-9658-71f2e62e64c9)
***
</details>
<details>
<summary style="cursor: pointer; list-style-type: none;">2.3 Création d'une VM.</summary>
Une fois le stockage créé, on pourra passer à la création de VMs.  
Dans l'onglet "Machines Virtuelles", vous allez créer une nouvelle VM, dans notre cas on l'appelera Windows_Server et on y installera une version Windows - Microsoft Windows Server 2022 (64 bits).

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/1d4b2faf-2dfd-4c26-8331-ee57276adcde)

***
Pour cette VM, on va sélectionner le Stockage qu'on vient de créer. Qui est donc celui du TrueNAS de 150go.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/de0f258b-abac-4807-bea7-875fe0b3ec12)
***
On va lui attribuer 2 coeurs, 2Go de RAM, 50Go de disque (en sélectionnant "A provisionnement dynamique", pour permettre de gérer le stockage en fonction du besoin).
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/3e2541d8-5e16-4669-a60f-661bbd704124)
***
On va aller chercher l'ISO qui est située dans la banque de données ISO déjà existante et on va y sélectionner le SERVER_EVAL.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/fbde5a18-244f-4e3e-b18b-da59ab7acfb3)
***
</details>
<details>
<summary style="cursor: pointer; list-style-type: none;">2.4 Configuration de Windows Server</summary>
On va ensuite lancer la VM pour démarrer l'installation, au démarrage il faudra sélectionner l'option "Boot normaly" et appuyer sur une touche pour lancer sur l'iso qu'on aura sélectionné.
L'installation lancée, on choisira d'installer le Windows Server 2022 Standard Evaluation (Desktop Experience), pour avoir une interface graphique. Dans une meilleure pratique on prendrait une version sans interface graphique pour limiter les failles de sécurité et améliorer les performances.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/247655bd-a25c-48ed-ae27-d518ed2235b4)
***
Il suffira ensuite de suivre les étapes d'installations, il n'y aura pas de complication. 
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/eadc7094-be40-4178-b576-b3bb34a742a3)

</details>