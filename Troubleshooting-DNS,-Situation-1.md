# Identification du problème
Tout d'abord on commence par démarrer le serveur DHCP grâce à la commande `dhcpd`, ainsi que le serveur DNS et SOA grâce à `named`. On peut vérifier si les serveurs sont bien démarré grâce à un `ps -A`

Lorsque l'on excécute la commande `ping 8.8.8.8` on vois qu'elle fonctionne, ce qui n'est pas le cas lorsque l'on `ping www.google.com`

<img width="408" alt="Capture d’écran 2024-12-03 180525" src="https://github.com/user-attachments/assets/710f6825-c4fb-4c21-bd13-6b20d32ffe77">



#  Collecte des symptômes

WireShark:

. Dans la Trace wireshark on peut voir que lors du `ping www.google.com`, le serveur DNS refuse de repondre au requête demander par le client.

<img width="659" alt="Capture d’écran 2024-12-03 171527" src="https://github.com/user-attachments/assets/23d4233c-e906-4e60-9139-0913651038fe">

. Le netstat montre que le client arrive bien à communiquer avec le serveur DNS

<img width="411" alt="image" src="https://github.com/user-attachments/assets/9b59fabe-110c-4781-be2a-095e2be541d5">


. On va effectuer sur la machine direction, un `nslookup www.google.com`, pour obtenir les informations concernant www.google.com sur le serveur DNS

<img width="413" alt="Capture nslookup 2024-11-28 154732" src="https://github.com/user-attachments/assets/7f5fe989-c4e3-445e-8207-97a5f90ce7ef">


Cela signifie que la requête DNS est refuser intentionnellement et qu'il faut donc vérifier la configuration serveur DNS.


. Lorsque l'on effectue toujours sur la machine direction un `dig`, on peut aussi voir le statut **REFUSED**

<img width="409" alt="Capture d’écran 2024-12-03 205257" src="https://github.com/user-attachments/assets/9eca1727-4e81-4962-9419-2da8d471b26e">

. Lors de l'exécution d'un `dig -x` on remarque également une erreur 

<img width="412" alt="Capture d’écran 2024-12-03 221809" src="https://github.com/user-attachments/assets/222bc413-1b42-49e5-b36e-3a6ce5e2104a">

le `WARNING: recursion requested but not available` ne permet pas la récursion pour les requêtes venant du client

. On peut également lancer le seveur DNS en mode premier plan grâce a `named -g`, qui permettra d'afficher les **logs** directement dans le terminal du resolver. Et lorsqu'on effectue un `ping www.google.com` sur direction, on peut voir ceci 

<img width="567" alt="image" src="https://github.com/user-attachments/assets/ff35a36d-a783-45d1-abe4-91627e5a2dea">

signifie que le DNS refuse les requêtes faite par le client.

.  Sur le résolveur on effectue la commande `named-checkconf`, pour s'assurer que la configuration du fichier named.conf est correct

<img width="503" alt="Capture name-checkconf 2024-11-28 154852" src="https://github.com/user-attachments/assets/7a290050-3671-4fe1-933e-c3a4f8dd9daa">





# description du problème

. En ce qui concerne l'erreur **REFUSED**, ça signifie que le serveur DNS refuse la requête DNS demander par le client direction


. Dans le `named -g`, ici, 

<img width="567" alt="image" src="https://github.com/user-attachments/assets/2e6c518c-e0b1-4ea1-9ffe-4f2183a5a49d">

l'erreur `allow-query-cache did not match` signifie que les requêtes ont été bloquées car elles ne correspondent pas à la config du `allow-query-cache` dans le fichier named.conf. Ce qui signifie qu'il y a une mauvaise configuration d'adresse ip dans le named.conf. Cette mauvaise config pourrais empêcher l'exécution de requêtes recursives

<img width="283" alt="image" src="https://github.com/user-attachments/assets/7618ae49-fa54-449a-a7e0-4d972749e229">


. Pour l'erreur `NXDOMAIN`, signifie que le serveur DNS n'a pas trouvé aucun enregistrement PTR correspondant à l'adresse demander.

<img width="412" alt="Capture d’écran 2024-12-03 221809" src="https://github.com/user-attachments/assets/b562ddbc-2af2-4c49-9973-cc69acd06a1a">

Le `AUTHORITY SECTION` indique que la zone `168.192.IN-ADDR.ARPA` est définie sur le DNS mais qu'il n'y a pas d'enregistrement PTR spécifique.


. L'erreur du named-checkconf,

<img width="409" alt="Capture d’écran 2024-12-03 211133" src="https://github.com/user-attachments/assets/9aee22d1-0e76-4b20-95ba-6f57c7a99c0f">

Signifie que l'avertissement `forward first;` suggère d'utiliser `forward only;` pour éviter les tentatives de résolution locale.

# Proposition de solution

. Modifier l'ip du allow-recursion.

<img width="275" alt="Capture d’écran option 2024-12-04 002440" src="https://github.com/user-attachments/assets/943d926c-65aa-4ee5-9966-b7367dad2e47">


. Ajout du `forward only;` pour pouvoir faire un `dig -x`

<img width="330" alt="Capture d’écran zone2024-12-04 002440" src="https://github.com/user-attachments/assets/62d00fe2-f374-474f-b1a1-f787784fef98">

# Affichage après correction

Le `ping www.google.com` fonctionne 

<img width="412" alt="Capture d’écran 2024-12-04 140951" src="https://github.com/user-attachments/assets/f199afa6-ac9b-4225-98c2-a6bf201ae5b0">

Ainsi que le `ping www.woodytoys.lab` et le `dig -x`

<img width="407" alt="Capture d’écran 2024-12-04 141112" src="https://github.com/user-attachments/assets/8af3ea18-f7e5-4371-ba11-6b9cf418eb06">




