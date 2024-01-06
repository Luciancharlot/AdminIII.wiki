> Groupe 3TL1-5  
Auteur : Bryan Devos, Lucian Charlot

# 1. Changer le Hostname et le nom iqn de l'ESXi
<details>
<summary style="cursor: pointer; list-style-type: none;">1.1 Activation du protocole SSH dans la machine hôte ESXi</summary>
Pour accéder à la machine hôte de notre interface ESXi en SSH, nous devons d'abord activer le protocole.  
Pour ce faire, il faut aller dans l'onglet "Gérer" dans notre interface ESXi. Dans l'onglet "Services" on aura une liste reprenant les différents services disponibles. Il faudra activer le service "TSM-SSH".

<details>
<summary style="cursor: pointer; list-style-type: none;">Image</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/6b8123bb-a71e-4ce9-9d9d-e771c91c2c4b)  

</details>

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
<summary style="cursor: pointer; list-style-type: none;">2.4 Configuration de Windows Server.</summary>
On va ensuite lancer la VM pour démarrer l'installation, au démarrage il faudra sélectionner l'option "Boot normaly" et appuyer sur une touche pour lancer sur l'iso qu'on aura sélectionné.
L'installation lancée, on choisira d'installer le Windows Server 2022 Standard Evaluation (Desktop Experience), pour avoir une interface graphique. Dans une meilleure pratique on prendrait une version sans interface graphique pour limiter les failles de sécurité et améliorer les performances.

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/247655bd-a25c-48ed-ae27-d518ed2235b4)
***
Il suffira ensuite de suivre les étapes d'installations, il n'y aura pas de complication. 
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/eadc7094-be40-4178-b576-b3bb34a742a3)
***
Une fois arrivée dans la session du Windows Server, on va aller dans les paramètres pour changer le nom de la machine. Dans notre cas on va simplement l'appeler "Windows-Server". Et on en profitera pour mettre le bon fuseau horaire.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/d21002d4-e671-4c89-87ea-d9da984dd0ca)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/1333f9ec-54c4-4b14-adad-a3f397422f31)
***
Il faudra ensuite, dans les propriétés de notre connexion internet, mettre cette machine en IPV4 Statique, dans notre cas : 172.31.234.2, avec le masque 255.255.255.0.
En DNS Server, nous mettrons sa même adresse, puisqu'il sera son propre serveur DNS.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/a6d742b4-2ff0-42e4-aa9c-865cbec692b6)
***
Il faudra impérativement redémarrer la machine pour mettre tout les changements bien à jours.
On va ensuite aller dans le Server Manager pour faire les configurations suivantes.
On va rajouter les roles Active Directory, DNS, DHCP et File Sharing à notre Serveur.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/581aac8f-6a11-4777-a04d-8bdc26c8e8f9)
***
Une page va s'ouvrir pour nous permettre d'ajouter des rôles. On accepter la première étape.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/ee2f10b9-4871-4254-98d2-6d5450f76f89)
***
On va rester sur des rôles de bases.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/db84e728-a257-4149-96b1-3c4ffb01c098)
***
Pour le serveur de destination, on va bien évidement sélectionner notre Windows Server (celui dans lequel on est).
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/f06a2af5-bbe2-4bc1-b90d-5d9758927e32)
***
On va ensuite sélectionner tous les rôles que l'on veut lui attribuer.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/f22e5055-003b-4a4e-89a6-1039046626a4)
***
On pourra ensuite passer toutes les étapes jusqu'à arriver au moment de l'installation de ceux-ci.
Quand l'installation sera terminée, on pourra voir que nos rôles ont bien été rajoutés.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/eaf88d0a-136d-4b0f-ab88-2fff6a43a230)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/c2d9343b-4c67-40ba-b3a0-ce4ebe15e45f)
***
Pour terminer la configuration de notre serveur, il restera encore quelques étapes qui seront répertoriées dans le petit onglet en forme de drapeau dans le Server Manager. 
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/9977a9d6-0c2c-40e6-885e-051cd4610a2c)
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/30a9e313-1961-41cf-b439-82caa6be2297)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/28f71a3c-9a2e-4f0a-859e-acdbb6e9be4f)
***
Un avertissement nous dira qu'une délégation pour ce serveur DNS n'a pas pu être faite parce qu'il n'y a pas eu d'autorisation de la zone parente. Dans ce cas ci, on pourra passer cette étape sans soucis.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/1a1849aa-335c-44ae-bae2-c0431335f5ec)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/fe0a5fc2-24c5-4132-8fab-e7ccb236a76c)
***
Avant l'installation, un check des prérecquis sera fait, et normalement tout devrait passer sans problème.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/dae091c9-d6bd-4962-8815-5cfd2dfda8db)
***
Une fois l'installation faite, on pourra voir que le nom de la session aura changé par rapport aux configurations qu'on aura faites. On peut aussi voir que tous nos rôles ont bien été lancés.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/4ad5bb4b-99e8-4ae0-9f2e-bdd96fff9134)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/445e8025-3e4e-495c-ab9e-9696bae31cc2)
***
En invite de commande dans le Windows Server, on peut voir avec la commande "dcdiag" que tout est passé.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/c47b4017-54c0-48df-9a65-1c0400155a08)
***
Pareil avec la commande dcdiag /test:DNS
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/37cdf508-8496-4edc-8221-8e900c59a958)
***
</details>
<details>
<summary style="cursor: pointer; list-style-type: none;">2.5 Configuration DHCP</summary>

Pour que notre Windows Serveur en tant que DHCP fonctionne, il faut configurer celui-ci complètement pour pouvoir le lancer.  
Pour se faire, nous devrons aller dans les propriétés de notre DHCP, qu'on peut trouver en tapant simplement "DHCP" dans notre barre de recherche Windows.  
Une fois dans les propriétés, vous aurez accès à un répertoire nommé windows-server.grp34.lab avec dedans une catégorie IPv4 et IPv6.

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/1e40b487-c4e0-4acf-a7f8-42d590f75500)
***
Dans notre cas c'est l'IPv4 qui nous intéresse, il faudra faire un clic droit sur celui-ci et faire "New Scope". Cette manoeuvre va nous faire apparaître un menu de configuration. Nous pourrons passer la première étape pour démarrer la configuration.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/757b7e66-e0b5-4941-ac4e-ccef0f131c02)
***
Il faudra donner un nom à ce scope afin de pouvoir l'identifier. Et bien évidemment il faudra donner une adresse de début et une de fin pour ce DHCP.  
Nous pourrons ensuite laisser les étapes par défaut jusqu'à la prochaine étape d'adressage.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/8da01015-0e43-4444-a8fb-e4e7161e0d7c)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/917e0dc7-5821-48c6-a9af-d25ec826b4f2)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/b320d1a7-0b4f-49c2-9934-587959319594)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/cba7ddf9-93db-419e-b1c7-11e9225c1b59)
***
N'ayant pas de router, par défaut nous allons mettre la même défault gateway que pour notre Windows Server (172.31.234.254). Et on pourra encore passer les étapes en laissant les valeurs par défaut jusqu'à la finalisation de la configuration.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/0471c47d-4ddf-4230-bff5-044548e543c1)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/6c0e355a-c30c-413f-bd9e-a9d9c429b7ac)
***
Une fois que tout ça est fait, il faudra redémarrer la machine pour s'assurer que tout est bien mis en place.

</details>

# 3. Questions
<details>
<summary style="cursor: pointer; list-style-type: none;">Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?</summary>

***
Une Organisational Unit fait partie de la structure d'annuaire (Active Directory). Elle permet d'organiser et de hiérarchiser les objets comme par exemple les utilisateurs, les groupes, les ordinateurs qui font partie d'un Active Directory.  
Elle permet de structurer de manière logique les ressources de l'organisation, ce qui facilite la gestion et l'application de stratégies.  
  
Dans un Active Directory, elle peut avoir plusieurs caractéristiques :
* Conteneur logique : Elle peut regrouper des objets en fonction de critères organisationnels.
* Politique de groupe : Elle permet d'appliquer des politiques sur des groupes bien précis.
* Hiérarchie : En en ayant plusieurs, on peut y appliquer une hiérarchie. Ca peut aider dans les entreprises pour mieux voir la structure organisationnelle réelle de celle-ci.
</details>
<details>
<summary style="cursor: pointer; list-style-type: none;">Qu'est-ce qu'une GPO? A quoi ça sert?</summary>

***
Un GPO (pour Group Policy Object), c'est une fonctionnalité d'Active Directory. Cette fonctionnalité permet de gérer la configuration des ordinateurs et utilisateurs dans un environnement Windows.  
Un GPO permet de définir facilement des paramètres de sécurité, des configurations du système d'exploitation, des scripts de connexion, etc, des différents postes qui se trouvent dans un Active Directory.
</details>
<details>
<summary style="cursor: pointer; list-style-type: none;">Dans les User Groups, quelle est la différence entre un Security Group et un
Distribution group? Quels sont les scopes possible d’un Security Group et à quoi
correspond chaque scope?</summary>

![image](https://github.com/Luciancharlot/AdminIII/assets/91597965/8f350da6-a0a0-46e6-b320-fc70a02c83c8)

</details>