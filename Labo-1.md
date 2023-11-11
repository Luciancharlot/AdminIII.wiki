> Groupe 3TL1-5  
Auteurs : Bryan Devos, Delaunois Louis et Charlot Lucian

# 1. INITIALISATION ESXI
<details>
<summary style="cursor: pointer; list-style-type: none;">1.1 Allocation de 3 espaces mémoires dans la Vm Esxi</summary>
Tout d'abord, nous décidons de partitionner le disque principal allioué pour Esxi en plusieurs disques de 25GB, qui nous serviront pour les Vm Centos7 plus tard.
</details> 

***

<details>
<summary style="cursor: pointer; list-style-type: none;">1.2 Installation du package et initialisation avec VmWare</summary>
La première étape de ce TP fut d'aller chercher le zip de la Vm hyperviseur Esxi et de l'initialiser avec VmWare.   
Suite à cela, après avoir définit un mot de passe ROOT, nous arrivons sur un écran comportant les informations nécessaires pour un accès en gestion l'hyperviseur Esxi avec une adresse IP locale.  

***

![image](https://github.com/Luciancharlot/AdminII/assets/120590260/2454b345-597c-49ca-9f40-7b364308457c)

***
</details> 

***

<details>
<summary style="cursor: pointer; list-style-type: none;">1.3 Interface de gestion dans un navigateur  </summary>  
Ensuite, dans l'interface de gestion, Esxi nous permet d'initialiser et de gérer des machines virtuelles.

***

![image](https://github.com/Luciancharlot/AdminII/assets/120590260/842f60e2-62b3-4c38-99b1-a890eac0c782)

***
</details> 

# 2. INITIALISATION DES VM CENTOS7
<details>
<summary style="cursor: pointer; list-style-type: none;">2.1 Initialisation des 3 disques pour les Vm</summary>  
Une fois dans Esxi, nous créons 3 disques qui auront tous leurs propres Vm installées.  
L'une s'appellera client, l'autre serveur et la dernière routeur.  

***

![image](https://github.com/Luciancharlot/AdminII/assets/120590260/fc0df9e6-c79d-4af0-9499-1ad27dca8033)

***
</details> 

***

<details>
<summary style="cursor: pointer; list-style-type: none;">2.2 Initialisation des Vm Centos7</summary>  
Ensuite, nous installons les 3 Vm centos7. L'ensemble des Vm seront initialisées avec l'interface réseau sur VM network afin d'installer d'abord tout les packages avec une connexion internet. La config sera un Os Linux, sur base de l'iso Centos7 fourni pour ce TP.

***

![image](https://github.com/Luciancharlot/AdminII/assets/120590260/3204a00b-1abd-4a14-8a66-17329cc074a0)

***
</details> 

***
<details>
<summary style="cursor: pointer; list-style-type: none;">2.3 Configuration des VM</summary>  
Premièrement nous modifions le fichier resolv.conf afin de lui donner l'accès à internet.

***

![image](https://github.com/Luciancharlot/AdminII/assets/120590260/02b54cca-0c7a-46c7-8352-41fe980877b8)

***
Ensuite nous installons les packages nécessaires pour les machines sur les 3 Vm : 
* `sudo yum install net-tools`
* `sudo yum install nano`
* `sudo yum install links`
* `sudo yum install traceroute`  

De plus seulement sur le serveur, nous installons http : 
* `sudo yum install httpd`

</details> 

***
<details>
<summary style="cursor: pointer; list-style-type: none;">2.4 Déplacement des Vm dans les Vlan</summary>  
Chaque Vm après avoir été initialisée devra être déplacée dans son Vlan (port-groupe) respectif, dans notre cas client en 192.168.20.0, serveur en .30.0 et routeur sera dans les deux Vlan grâce à l'ajout d'un interface réseau dans les propriétés de la Vm.

</details>

***

<details>
<summary style="cursor: pointer; list-style-type: none;">2.5 Modification des Ips et des passerelles</summary>  
La commande `nmtui` sera celle qui nous permettra d'effectuer la plupart des modifications.

***

![image](https://github.com/Luciancharlot/AdminIII/assets/120590260/60d33b57-86b3-45b8-9516-708796dc89b6)


***

Pour client, nous donnerons grâce à la commande `nmtui` l'IP 192.168.20.1 et la passerelle à 192.168.20.254 (adresse de l'interface du routeur correspondante à ce Vlan).  

Pour serveur, nous donnerons grâce à la commande `nmtui` l'IP 192.168.30.1 et la passerelle à 192.168.30.254 (adresse de l'interface du routeur correspondante à l'autre Vlan).  

Pour routeur, chaque interface sera configurée avec l'Ip de la Vlan correspondante :  

* VLAN20 : ENS192:192.168.20.254  

* VLAN20 : ENS224:192.168.30.254
</details>

***

<details>
<summary style="cursor: pointer; list-style-type: none;">2.6 Réglage du routeur</summary>  
Il est important d'ajouter la ligne `net.ipv4.ip_forward = 1` dans le fichier /etc/sysctl.conf.   

Si cette ligne existe déjà avec la valeur mise a ‘0’, changez la valeur.  
   
Ensuite lancez la commande `sysctl -p /etc/sysctl.conf`.  
     
Et redémarrez le service network avec `service network restart`.
</details>

# 3. VISUALISATION DE LA PAGE
Avant de vouloir visualiser la page, il faut vérifier que toutes les interfaces sont actives avec la commande `nmtui` sur chaque machine.  




# ? Troubleshooting
<details>
<summary style="cursor: pointer; list-style-type: none;">?.1 Problème d'installation des packages</summary>

***



***
</details> 


