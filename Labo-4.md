> Groupe 3TL1-5  
Auteur : Bryan Devos, Lucian Charlot, Louis Delaunois, Amaury Grotard  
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

Et ensuite, il vous reste à cliquer sur "Share". Voici votre dossier partagé pour le groupe HR. mais il manque encore le mappage d'un disque réseaux afin qu'ils aient un accès aux fichiers. ceci est expliqué à l'étape suivante.

***

Cela dit , il pourrait être utile de déjà placer votre fichier [utilisateurs.csv](https://github.com/Luciancharlot/AdminIII/blob/main/utilisateurs.csv) dans ce dossier partagé, qui lors du mappage se retrouvera disponible sur le disque.

<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/5dba32df-acd0-493f-93cf-dadc7d2814b5)

</details>

***

</details>


<details><summary style="cursor: pointer; list-style-type: none;">1.3 Création d'une GPO pour effectuer un mappage de disque</summary>

Afin de fournir l'accès à nos users HR au(x) fichier(s) de configuration, nous devons créer une GPO (Group Policy Management). Pour cela, rendez-vous dans votre "Server Manager" -> "Tools" -> "Group Policy Management".
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/6310aa75-69de-40fe-94ae-c9b7d5581dc8)

</details>

***

Ensuite, faites un click-droit sur votre domaine se trouvant dans "Forest: votrenomdedomaine" -> "Domains" -> "votrenomdedomaine". Cliquez sur "Create a GPO in this domain..."
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/fc35cbfa-e714-4c2c-aa68-d90233ab5121)

</details>

***

Nommez la "MappageDisk", en source "none".
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/859ba834-dcbd-4be9-b530-2b6acf90c59a)

</details>

***

Votre GPO s'affichera en dessous de votre "Default Domain", vous devrez faire clique-droit dessus et "edit" afin d'atteindre sa configuration. Une fois dans l'edit, vous devrez vous rendre dans "User configuration" -> "Windows settings" -> click-gauche sur "Drive maps", et vous arriverez sur la page imagée ci-dessous.
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/9bd54ee1-f730-4ac8-8e04-836b7f814539)

</details>

***

Vous devrez faire click-droit dans la zone blanche de droite et faire "new" -> "Mapped Drive". Vous arriverez dans les propriétés à définir pour votre disque mappé. Vous devrez entrer dans "location" le chemin **RESEAU** de votre fichier partagé (que vous obtenez en allant dans les "propriétés" du dossier, "partage" et vous copiez le chemin réseau), et appliquer "Show this drive" et "Show all drives" en bas. Ensuite "Apply" et "Ok".
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/87799e41-6fd4-41d8-828d-4e16e7cd21ee)

</details>

*** 

Revenez ensuite sur votre fenêtre "Group Policy Management". Cette fois-ci cliquez (click-gauche) sur votre "MappageDisk", et ensuite dans "Security Filtering" cliquez sur "Add". Vous ajouterez pour un **Object** = "User, Group, or Built-in security principal", pour votre **location** (domaine) = "grp34.lab" (dans notre cas), un Object Name = "HR" en tapant dans la zone blanche en bas. cliquez ensuite sur "Ok".
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/a3d2677e-f52d-4e2d-80f4-3506eb6cfd8d)

</details>

***

Afin d'appliquer ces changement, ouvrez une commande via "Ctrl-R", et en tapant ouvrir: "cmd" puis "ok". Entrez la commande `gpupdate /force` puis "enter". Vous devriez voir votre disque réseau apparaître en dessous de votre disque principal `C:`.
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/d1f28a06-e2c3-4c71-9b0f-e90c370bb89d)  
![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/3c298f77-0e1c-4b25-9925-4c3455afc34a)


</details>

***

Votre disque réseau basé sur votre fichier partagé est désormais créé, et contient votre `utilisateurs.csv` précédemment déplacé dans le fichier.

</details>


# 2 Exécution automatique du script

<details>
<summary style="cursor: pointer; list-style-type: none;">2.1 Création des automatisations</summary>

Afin d'automatiser les scripts, Ouvrez votre "Tasks Scheduler" depuis le Dashboard de votre "Server Manager". Ensuite, dans l'espace blanc répertoriant vos tâches, faites "click-droit" et `Create new task...`.
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/f151c034-5d77-413f-94b3-8d381a8c960c)
![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/e7057b2a-e555-46ee-831d-78a1949eec1a)


</details>

***

Nous allons appeler cette tâche "auto users", qui sera la tâche qui rafraîchira les utilisateurs contenu dans `utilisateurs.csv`. Sélectionnez la case permettant l'exécution malgré que l'on soit déconnecté, ainsi que les plus haut privilèges.
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/60f9d0be-b13c-46ca-9fbd-cc8828388c1d)

</details>

***

Ensuite, dans "Triggers" (déclenchements), vous ferez "New" -> cliquez sur "Daily" -> "repeat task every : "1 hour" -> vérifiez qu'elle est bien "enabled". Puis "Ok".
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/daaa3adc-b6fd-4fe7-ac86-8d71c5203f01)

</details>

***

Par la suite, dans "Actions", vous allez sélectionner les scripts à exécuter. Pour cela cliquez "New" -> action : "Start a programm" -> et naviguez afin de trouver votre fichier `Create.ps1` (qui pour nous se trouve dans un dossier "scripts" sur le bureau). Appuiez ensuite sur "Ok".
Vous allez refaire une **DEUXIEME** action, toute identique, mais en allant chercher le fichier `Delete.ps1`. Vous devriez désormais avoir définit vos 2 actions.
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/f7ca00f9-f40c-4009-91b9-ed777993889d)  
![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/d694e139-b983-41f3-bda6-6f70a27ac63d)

</details>

***

Pour finir, dans "Conditions", **décochez** la conditition "Start the task only if the computer is on AC power", et vérifiez que le reste des conditions est bien comme dans l'image ci-dessous. si oui, cliquez sur "Ok".
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/a033893a-1a66-4ace-bd0e-947e1293b231)

</details>

***

Vous êtes au bout ! Vous avez désormais des scripts automatisés, basés sur un fichier de configuration atteignable et modifiable par les utilisateurs de la zone "HR".
<details>
<summary style="cursor: pointer; list-style-type: none;">Aide visuelle(image)</summary> 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/fd556ac4-8f3e-4523-9fbd-0222a72ad411)

</details>