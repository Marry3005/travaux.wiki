# Identification du problème

. Le client n'arrive pas a ping www.woodytoys.lab

<img width="407" alt="Capture d’écran 2024-11-29 195512" src="https://github.com/user-attachments/assets/d7dbb1a0-30b3-46db-b156-57cd0ae8cb5f">



# Collecte des symptômes

. Sur le resolver lorsqu'on effectue un named-checkconf il n'y a pas de problème.
On peut donc aller voir dans le named.conf via la commande cat 

<img width="408" alt="Capture d’écran 2024-11-29 195622" src="https://github.com/user-attachments/assets/0527dc3b-04cb-40e7-b314-9a818ad5ed06">


et on peut remarquer qu'il manque les zones woodytoys et woodytoys-reverse

# Description du problème

Le client ne sais pas ping www.woodytoys.lab car les zones ne sont pas configurer sur le resolveur

# Proposition de solution

. Ajout des zones dans le resolver

<img width="408" alt="Capture d’écran 2024-11-29 200054" src="https://github.com/user-attachments/assets/765d0137-2030-4be0-b1e7-8792e0015890">

Après l'ajout on peut voir que le client arrive à ping 

<img width="408" alt="Capture d’écran 2024-11-29 200350" src="https://github.com/user-attachments/assets/4801b2b4-a338-4187-8271-4a528159f1ab">



