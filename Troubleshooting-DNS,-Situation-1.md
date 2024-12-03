# Identification du problème
Tout d'abord on commence par démarrer le serveur DHCP grâce à la commande **dhcpd**, ainsi que le serveur DNS et SOA grâce à **named**. On peut vérifier si les serveurs sont bien démarré grâce à un **ps -A**

Lorsque l'on excécute la commande ping 8.8.8.8 on vois qu'elle fonctionne, ce qui n'est pas le cas lorsque l'on ping www.google.com

<img width="408" alt="Capture d’écran 2024-12-03 180525" src="https://github.com/user-attachments/assets/710f6825-c4fb-4c21-bd13-6b20d32ffe77">



#  Collecte des symptômes

WireShark:
. Dans la prace wireshark on peut voir que lors du ping www.google.com, le serveur DNS refuse de repondre au requête demander par le client.

<img width="659" alt="Capture d’écran 2024-12-03 171527" src="https://github.com/user-attachments/assets/23d4233c-e906-4e60-9139-0913651038fe">


. On va effectuer sur la machine direction, un nslookup www.google.com, pour obtenir les informations concernant www.google.com sur le serveur DNS

<img width="413" alt="Capture nslookup 2024-11-28 154732" src="https://github.com/user-attachments/assets/7f5fe989-c4e3-445e-8207-97a5f90ce7ef">


Cela signifie que la requête DNS est refuser intentionnellement et qu'il faut donc vérifier la configuration serveur DNS.


. Lorsque l'on effectue toujours sur la machine direction un **dig**, on peut aussi voir le statut REFUSED

<img width="409" alt="Capture d’écran 2024-12-03 205257" src="https://github.com/user-attachments/assets/9eca1727-4e81-4962-9419-2da8d471b26e">

.  Sur le résolveur on effectue la commande named-checkconf, pour s'assurer que la configuration du fichier named.conf est correct

<img width="503" alt="Capture name-checkconf 2024-11-28 154852" src="https://github.com/user-attachments/assets/7a290050-3671-4fe1-933e-c3a4f8dd9daa">





# description du problème

. En ce qui concerne l'erreur REFUSED, ça signifie que le serveur DNS refuse la requête DNS demander par le client direction


. L'erreur du named-checkconf, signifie que les zones qui sont de type forward doivent également contenir forward only.

# Proposition de solution

. Pour corriger l'erreur REFUSED on va modifier, à l'aide de nano, le num du réseau en 192.168.0.0

<img width="495" alt="Capture network 2024-11-28 172704" src="https://github.com/user-attachments/assets/f4865918-95ec-4766-a430-0feb37ede028">

Après ce changement il est possible de ping www.google.com et www.woodytoys.lab

. Pour régler le problème du forward, on ajoute dans les 2 zones de type forward, "forward only".

<img width="382" alt="Capture zone 2024-11-28 172704" src="https://github.com/user-attachments/assets/c86af4ad-07f4-45d0-9e45-678f75fc8d6d">

Une fois le changement effectuer lorque l'on fait un dig -x, il nous renvoie bien le nom du serveur qu'on demande.




