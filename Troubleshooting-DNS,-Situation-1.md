# Identification du problème

<img width="410" alt="Capture client 2024-11-28 154644" src="https://github.com/user-attachments/assets/aa63b1ba-c76b-4517-88a8-b9df0fad48d6">

Lors de l'exécution du ping, l'accès au site internet n'est pas possible, une erreur nous indique que le nom de domaine www.google.com est temporairement défaillant.

#  Collecte des symptômes

Pour commencer on effectue, toujours sur la machine client, un nslookup www.google.com, pour identifier le problème et pour pouvoir suivre le chemin de la requête.

<img width="413" alt="Capture nslookup 2024-11-28 154732" src="https://github.com/user-attachments/assets/7f5fe989-c4e3-445e-8207-97a5f90ce7ef">

On peut remarquer que le serveur ne peut trouver www.google.com

