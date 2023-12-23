> Groupe 3TL1-5  
Auteur : Bryan Devos, Lucian Charlot, Louis Delaunois  
Date d'édition : 22/12/2023

# 1. Partage de fichiers
<details>
<summary style="cursor: pointer; list-style-type: none;">1.1 Créer un groupe de sécurité "HR"</summary>

Le partage de fichiers se fait avec un groupe de personnes spécifiques. Pour cet exemple, nous avons pour objectif de partager des fichiers avec un groupe nommé "HR".    
On va donc commencer par créer ce groupe dans notre AD de notre Windows Server. Les étapes sont les mêmes que dans le labo 3.
  
Dans l'onglet "Tools" de notre server manager, nous allons aller dans "Active Directory Users and Computers" et on va créer notre nouveau groupe dans le domaine.
  
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/08ace6b5-7852-40bc-a0d9-080792bee7e1)

</details>
  
  
Nous y rajouterons ensuite les users concernés.  
  
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/e30cbbd5-c424-48cb-aba9-c4592eb6ccee)

</details>


***

</details>
<details><summary style="cursor: pointer; list-style-type: none;">1.2 Création du dossier partagé</summary>
Une fois que notre groupe est créé, nous allons créer un nouveau dossier dans notre Explorateur Windows. Nous spécifierons seulement que celui-ci ne sera accessible à un certains groupe (qui dans notre cas, sera le groupe "HR").   
    
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/c31aa7a5-b957-436c-975e-3119654daa85)

</details>

***

Une fois créé, nous ferons un clic droit sur ce nouveau dossier pour restreindre son accès à des personnes spécifiques.  
  
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/0a37415e-72f8-41ba-8404-193ed87f61f3)

</details>

***
Nous aurons alors une nouvelle fenêtre qui apparaîtra, avec un menu déroulant où nous irons sélectionner "Trouver des personnes"/"Find people".  
  
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/b0a2661e-e1af-4b9b-9e8d-5203166a1b3e)

</details>

***
Nous pourrons alors spécifier le nom du groupe "HR". Il devrait être souligné après avoir appuyé sur "Check Names", cela nous indiquera que le nom de groupe a bien été retrouvé. Et nous appuierons sur OK.

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/3ef7c9d2-a116-483e-a9a5-31fb7bdcdd27)

</details>

***
Par défaut, le niveau de permission sera en lecture seulement, il suffira de changer cette permission pour permettre aux personnes de HR de déposer des fichiers dans le nouveau dossier partagé.  
  
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/ce50f3e0-b684-4942-8dbf-fa01c61ba717)

</details>

***

On verifie notre disque sur l'ordinateur en se randant sur sur le poste utilisateur que vous avez ajouté au groupe de sécurité plus haut, et aller dans l'invite de commande et tapez la commande suivante ``gpupdate /force``.

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/91597965/1c6c63bc-163f-471a-bb76-0d2cc6928c5e)
</details>

***

Et ensuite rendez vous dans votre explorateur de fichier et dans 'This PC' vous devrez apercevoir le disque réseau apparaître.
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/91597965/5d39720c-2d8a-4b97-ae55-dcfdba5bd36d)

</details>

</details>

# 2. Exécution automatique du script

<details>
<summary style="cursor: pointer; list-style-type: none;">1. Création des scripts</summary>

Pour permettre à nos utilisateurs ayant accès aux deux fichiers partagés 'utilisateurs.csv' et 'suppression.csv' de créer et supprimer des utilisateurs en utilisant ces fichiers CSV, nous allons développer deux scripts. Ces scripts liront les deux fichiers CSV et se baseront sur leur structure pour effectuer la création et la suppression des utilisateurs. 

Commencez par ouvrir Windows PowerShell ISE pour démarrer ce processus.


<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/91597965/07958d73-35ae-48f6-9dd2-786c9183c8b4)

</details>

***

Ensuite vous devrez copier et coller ses 2 scripts:
1. [Celle de création](https://github.com/Luciancharlot/AdminIII/blob/main/utilisateurs.csv)
2. [Celle de supression](https://github.com/Luciancharlot/AdminIII/blob/main/supression.csv)   

Les fichiers CSV doivent être structurés de cette manière pour que les scripts Powershell fonctionnent.

Pour le premier fichier csv 'utilisateurs.csv', il faut crée les colonnes suivantes :Prénom, Nom, NomUtilisateur, Complet(nom complet), password. Et compléter les bonnes informations dans les bonnes colonnes.

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/91597965/8973a1b6-580b-4e5d-a3f8-671a2b6f3e53)

</details>

Pour le deuxième fichier CSV 'suppression.csv'. Il faut simplement créer une colonne : Nom Utilisateur. Et notez le nom
d'utilisateur, de l'utilisateur qu'on a besoin de supprimer.

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/91597965/f1b31d71-3005-4318-82a4-c755ae2a199f)

</details>

***
Pour ce qui est des conditions, nous allons juste décocher le fait que le script s'arrête en cas de mise en économie d'énergie. De même pour l'option que arrête le script après 3 jours.

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/b173fc34-11b4-4285-9981-1b1d44949422)
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/ccacd98b-f722-4572-9c5e-f59372e431e4)

</details>

***


</details>


