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

</details>

# 2. Automatisation de tâches

<details>
<summary style="cursor: pointer; list-style-type: none;">1.1 Créer
automatiquement des comptes utilisateurs Active Directory</summary>
Il se peut parfois que l'on ai besoin d'automatiser des tâches pour nous faciliter les choses, et pour ça sur Windows il existe le "Task Scheduler".  
Pour créer une tâche qui se fera automatiquement, il faudra aller dans ce Task Scheduler et en créer une en cliquant sur "Create Task". On aura alors une nouvelle fenêtre qui va s'afficher. On devra donner un nom à cette tâche et la décrire.

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/5b8c6e35-f5bf-412b-9e9c-0099fee23e6b)

</details>

***
Une fois fait, nous pourrons choisir la récurrence de cette tâche en allant dans l'onglet "Triggers" et en en créant une nouvelle. Elle peut s'exécuter une seule fois comme le faire plusieurs fois dans la journée. Dans notre cas, nous voulons que celle-ci s'exécute toutes les heures.

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/014cb0ec-df55-4631-abc8-d36a77c93ea3)

</details>

***
Pour l'étape d'après, nous allons devoir attacher un script à cette tâche. Pour ce faire il faut se rendre sur l'onglet "Actions" et cliquer sur "New". [Notre script](https://github.com/Luciancharlot/AdminIII/blob/main/CreateUser.ps1) est en PowerShell et se basera sur un fichier CSV pour ajouter un/des utilisateur(s).

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/81daedac-52e8-457f-b2aa-828cde375b0e)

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
<details>
<summary style="cursor: pointer; list-style-type: none;">1.2 Modifier
automatiquement des informations sur des comptes utilisateur</summary>
Comme pour la création d'utilisateur, il faudra commencer par créer une nouvelle tâche qu'on nommera ici "UpdateUser".

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/91597965/9d94f5ec-e2c7-48ec-852d-9df42bf7f1dc)

</details>

***

Ensuite nous allons également pouvoir ajouter une nouvelle action avec [notre script](https://github.com/Luciancharlot/AdminIII/blob/main/UpdateUser).

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image2](https://github.com/Luciancharlot/AdminIII/assets/91597965/0bce2717-d092-4a9a-9caa-1cbcbb39e67c)

</details>

***

Comme nous n'avons pas besoin de récurrence pour ce script il ne sera pas nécessaire d'ajouter des "Triggers" ou "Conditions".
Pour les 2 scripts suivant ce sera pareil que celui ci en changeant bien les scripts.

</details>

<details>
<summary style="cursor: pointer; list-style-type: none;">1.3 Débloquer facilement le compte d’un utilisateur ayant dépassé le nombre de
tentatives de login erroné.</summary>

Pareil que le 1.2 mais avec [ce script](https://github.com/Luciancharlot/AdminIII/blob/main/UnlockUser)

</details>

<details>
<summary style="cursor: pointer; list-style-type: none;">1.4 Désactiver
automatiquement des comptes utilisateurs Active Directory</summary>

Pareil que le 1.2 mais avec [ce script](https://github.com/Luciancharlot/AdminIII/blob/main/DeleteUser)

</details>