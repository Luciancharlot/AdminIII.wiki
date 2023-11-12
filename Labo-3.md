> Groupe 3TL1-5  
Auteur : Bryan Devos, Lucian Charlot, Louis Delaunois, Amaury Grotard

# 1. Prise en main de la console ADUC
<details>
<summary style="cursor: pointer; list-style-type: none;">1.1 Ajouter des OU (Organizational Units)</summary>
Lors du démarrage du Windows Serveur, le Serveur Manageur se lance automatiquement. Une fois le tout initialisé et en fonctionnement, dans l'onglet "Tools" situé en haut à droite de la fenêtre, ouvrez la console "Active Directory Users and Computers".

***

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/f6b1d5e1-46d1-43c9-828e-39a58a7e11b8)

***

A la racine du domaine (grp34.lab dans notre cas), il existera déjà des "conteneurs" sous forme non hiérarchique. Il faudra donc par la suite y créer 3 Organizational Units qui se verront plus pratiques de par leur organisation hiérarchique : 
* Utilisateurs 
* Groupes
* Ordinateurs  

Pour se faire, il faudra effectuer un clic droit sur le nom de domaine, faire "new" (ou nouveau), et ensuite "new organizational unit". Il faudra donc effectuer cette opération pour les 3 noms cités précédemment. Une fois fait -, vous obtiendrez quelque chose comme ceci : 
  
*** 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/2144a378-2e00-42fe-aeb6-44014920cf04)

***

Dans l'OU "Utilisateurs", il faudra créer un nouvel utilisateur vous représentant et un nouveau groupe "étudiants" dans "Groupes".

*** 

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/49f0b9d3-0aee-41c8-8d7a-1b1b9e47b925)

*** 

Vous assignerez ensuite le profil au groupe avec "clic droit" et "add to a group".

***

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/736238aa-bf87-48ee-9ea4-a9ae94767768)

***

Il faudra lors de l'ajout déclarer le nom du groupe auquel vous souhaitez ajouter l'utilisateur. Le bouton "Check Names" vous permet de vérifier que le nom de groupe entré existe bien, et si c'est le cas, ce nom deviendra souligné. Une fois ceci effectué, un message de conformation apparaîtra.

***

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/b6ba14b9-2eb0-46d5-9528-ec5aa23b53bc)

***






</details>
<details><summary style="cursor: pointer; list-style-type: none;">1.2 Ajouter un ordinateurs dans le domaine.</summary>
Contrairement aux étapes précédentes, l'ajout d'un ordinateur nécessitera une étape supplémentaire pour se faire.  
Il faudra aller dans les propriétés de l'ordinateur cible et y changer son nom et l'inclure dans le domaine.

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/35ca846f-7f10-410b-9933-0ef8bd597e3c)
***

Nous l'appellerons "Client", et nous le mettrons membre d'un domaine qui est "grp34.lab".

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/73d6a0e4-9795-4fdb-abe3-938ecc74fae7)
***
Nous redémarrerons ensuite l'ordinateur Client pour prendre en compte les changements. Une fois redémarré, dans l'ADOC de notre Windows Server, nous pourrons apercevoir un nouvel ordinateur qui porte le nom Client.

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/04eabe82-66a2-4e4d-8591-e7f25f55377b)
***
Il nous suffira alors de le déplacer en faisant un clic droit dessus, un clic sur "Move" et de sélectionner l'OU "Ordinateurs" que nous avons créé auparavant.

***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/dfffd7c1-d213-4caa-a040-f87a762670dd)
***
Une fois que tout ça est fait, on pourra vérifier que c'est bon en essayant de nous connecter à notre session administrateur sur l'ordinateur Client.
***
![image](https://github.com/Luciancharlot/AdminIII/assets/117582919/6f0b6957-e5b6-4356-aea0-c6b5405892b6)
***
</details>