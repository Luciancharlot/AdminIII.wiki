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