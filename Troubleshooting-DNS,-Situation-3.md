# Identification du problème

Démarrer le serveur DHCP avec `dhcpd` et les serveur resolver et SOA avec `named`

. Le client n'arrive pas a ping www.woodytoys.lab

<img width="410" alt="Capture d’écran 2024-12-04 200702" src="https://github.com/user-attachments/assets/e6715c5a-9c46-4d24-818d-df16e71c80cb">


# Collecte des symptômes

. Trace wireshark, indique que le DNS n'a pas de config ou de zone du nom de domaine woowdytoys.lab

<img width="641" alt="Capture d’écran 2024-12-04 200629" src="https://github.com/user-attachments/assets/1cf05f53-d88a-49ed-a26f-2311511d5669">

. Le `nslookup` et `dig/dig -x` nous montre l'erreur `NXDOMAIN`

<img width="410" alt="Capture d’écran 2024-12-04 200804" src="https://github.com/user-attachments/assets/740884a9-6d43-4c8e-98e5-4050da8334eb">
<img width="411" alt="Capture d’écran 2024-12-04 200904" src="https://github.com/user-attachments/assets/c7dced24-50a4-495c-b11b-5e6065bf6d00">
<img width="411" alt="Capture d’écran 2024-12-04 201845" src="https://github.com/user-attachments/assets/e4bd0859-d100-483d-9276-9c2f4043f124">

. Le DNS lancer au premier plan nous montre ceci 

<img width="409" alt="image" src="https://github.com/user-attachments/assets/a797353d-f8cb-403d-ad77-602609686848">

L'erreur `network unreachable resolving` : le DNS n'a pas pu atteindre les NS 

L'erreur `ncache nxdomain`: signifie que le nom demander (www.woodytoys.lab) n'as pas été trouver

# Description du problème

. Le DNS ne trouve pas de domaine correspondant à www.woodytoys.lab, ce qui signifie que la zone est soit mal configurée soit elle n'existe pas 

. vérifier que la zone `woodytoys.lab` soit bien configurer dans le fichier named.conf du resolver

<img width="411" alt="image" src="https://github.com/user-attachments/assets/b2152213-d55e-4984-8156-da34bf8f0282">

Ce qui n'est pas le cas ici


# Proposition de solution


. Ajout des zones dans le resolver

<img width="408" alt="Capture d’écran 2024-11-29 200054" src="https://github.com/user-attachments/assets/765d0137-2030-4be0-b1e7-8792e0015890">

# Affichage après correction

Après l'ajout on peut voir que le client arrive à ping 

<img width="408" alt="Capture d’écran 2024-11-29 200350" src="https://github.com/user-attachments/assets/4801b2b4-a338-4187-8271-4a528159f1ab">



