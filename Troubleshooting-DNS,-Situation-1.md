# Identification du problème

<img width="410" alt="Capture client 2024-11-28 154644" src="https://github.com/user-attachments/assets/aa63b1ba-c76b-4517-88a8-b9df0fad48d6">

Lors de l'exécution du ping, l'accès au site internet n'est pas possible, une erreur nous indique que le nom de domaine www.google.com est temporairement défaillant.(REFUSED)

#  Collecte des symptômes

. Pour commencer on effectue, toujours sur la machine client, un nslookup www.google.com, pour identifier le problème et pour pouvoir suivre le chemin de la requête.

<img width="413" alt="Capture nslookup 2024-11-28 154732" src="https://github.com/user-attachments/assets/7f5fe989-c4e3-445e-8207-97a5f90ce7ef">

On peut remarquer que le serveur ne peut trouver www.google.com

. Toujours vérifier que le service DNS BIND est bien lancé, on utile pour cela la commande ps -A

<img width="407" alt="image" src="https://github.com/user-attachments/assets/c8ad6a77-0c8d-408d-a717-aeaff3e55663">

si le service n'est pas lancer on le lancer avec named

.  Sur le résolveur on effectue la commande named-checkconf, pour vérifier les syntaxes du fichier named. On remarque une erreur

<img width="503" alt="Capture name-checkconf 2024-11-28 154852" src="https://github.com/user-attachments/assets/7a290050-3671-4fe1-933e-c3a4f8dd9daa">





# description du problème

. En ce qui concerne l'erreur REFUSED, dans le resolveur on va à l'aide d'un cat named.conf, vérifier la configuration du resolveur.
Voici ce qu'il affiche 

<img width="490" alt="Capture d’écran 2024-11-28 172531" src="https://github.com/user-attachments/assets/8c59c7eb-cf53-4af1-b823-d89bb58034cf">

On vois que le num du réseau n'est pas bien définis.

. L'erreur du named-checkconf, signifie que les zones qui sont de type forward doivent également contenir forward only.

# Proposition de solution

. Pour corriger l'erreur REFUSED on va modifier, à l'aide de nano, le num du réseau en 192.168.0.0

<img width="495" alt="Capture network 2024-11-28 172704" src="https://github.com/user-attachments/assets/f4865918-95ec-4766-a430-0feb37ede028">

Après ce changement il est possible de ping www.google.com et www.woodytoys.lab

. Pour régler le problème du forward, on ajoute dans les 2 zones de type forward, "forward only".

<img width="382" alt="Capture zone 2024-11-28 172704" src="https://github.com/user-attachments/assets/c86af4ad-07f4-45d0-9e45-678f75fc8d6d">

Une fois le changement effectuer lorque l'on fait un dig -x, il nous renvoie bien le nom du serveur qu'on demande.




