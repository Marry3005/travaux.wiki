# Identification du problème

<img width="410" alt="Capture client 2024-11-28 154644" src="https://github.com/user-attachments/assets/aa63b1ba-c76b-4517-88a8-b9df0fad48d6">

Lors de l'exécution du ping, l'accès au site internet n'est pas possible, une erreur nous indique que le nom de domaine www.google.com est temporairement défaillant.

#  Collecte des symptômes

. Pour commencer on effectue, toujours sur la machine client, un nslookup www.google.com, pour identifier le problème et pour pouvoir suivre le chemin de la requête.

<img width="413" alt="Capture nslookup 2024-11-28 154732" src="https://github.com/user-attachments/assets/7f5fe989-c4e3-445e-8207-97a5f90ce7ef">

On peut remarquer que le serveur ne peut trouver www.google.com

. 

# description du problème

. En ce qui concerne l'erreur REFUSED, dans le resolveur on va à l'aide d'un cat named.conf, vérifier la configuration du resolveur.
Voici ce qu'il affiche 

<img width="490" alt="Capture d’écran 2024-11-28 172531" src="https://github.com/user-attachments/assets/8c59c7eb-cf53-4af1-b823-d89bb58034cf">

On vois que le num du réseau n'est pas bien définis.

# Proposition de solution

. Pour corriger l'erreur REFUSED on va modifier, à l'aide de nano, le num du réseau en 192.168.0.0

<img width="495" alt="Capture network 2024-11-28 172704" src="https://github.com/user-attachments/assets/f4865918-95ec-4766-a430-0feb37ede028">

Après ce changement il est possible de ping www.google.com et www.woodytoys.lab

.




