# Identification du problème

Tout d'abord on commence par démarrer le serveur DHCP grâce à la commande `dhcpd`, ainsi que le serveur DNS et SOA grâce à `named`. On peut vérifier si les serveurs sont bien démarré grâce à un `ps -A`

Le client direction ne ping pas `www.woodytoys.lab`

<img width="411" alt="Capture d’écran 2024-12-04 170627" src="https://github.com/user-attachments/assets/de7d5d95-d71c-4146-ace3-37537501aa64">




# Collecte des symptômes

.Dans wireshark, la trace nous montre que le DNS n'a pas de configuration ou de zone au nom de domaine indiqué 

<img width="646" alt="Capture d’écran 2024-12-04 170846" src="https://github.com/user-attachments/assets/a3630e08-5d56-4e87-b918-9d6a45108858">


. `nslookup www.woodytoys.lab`, indique la même chose que wireshark le DNS n'a pas trouvé de nom de domaine `www.woodytoys.lab`

<img width="409" alt="Capture d’écran 2024-12-04 174308" src="https://github.com/user-attachments/assets/ec882dcb-8ad8-40f6-b405-94d1263e5ec1">

. La commande `netstat` nous indique qu'il n'y a aucune connection active, qu'aucun service n'est a l'écoute

<img width="412" alt="Capture d’écran 2024-12-04 180304" src="https://github.com/user-attachments/assets/13f1c2cd-ae50-452a-909d-a27ad3825e59">

. Lorsque l'on effectue un `dig `et un `dig -x` on vois également l'erreur `NXDOMAIN` apparaitre.

<img width="409" alt="Capture d’écran 2024-12-04 181014" src="https://github.com/user-attachments/assets/b19703f9-f930-4dfc-aee3-bd6c7c87acdb">
<img width="404" alt="Capture d’écran 2024-12-04 181751" src="https://github.com/user-attachments/assets/01052499-9202-44ee-bc5c-98bf8814c13b">

. Démarrer le serveur DNS en premier plan grâceà `named -g`, voici ce qu'il nous retourne après le ping de www.woodytoys.lab

<img width="407" alt="Capture d’écran 2024-12-04 183617" src="https://github.com/user-attachments/assets/0125a6c1-49a5-42d2-a3b2-93684b4a5ed3">

erreur : `network unreachable resolving` signifie DNS essaye de contacter certain serveur/adresse ip mais échoue.

. Sur le serveur DNS, effectuer commande `named-checkconf` pour vérifier la configuration du fichier `named.conf`

<img width="410" alt="Capture d’écran 2024-12-04 180809" src="https://github.com/user-attachments/assets/d2c82121-ebd5-4f63-9bfa-c86cff881bd9">

. Sur le SOA effectuer un `netstat -nltpu`

<img width="408" alt="Capture d’écran 2024-12-04 185700" src="https://github.com/user-attachments/assets/9cd13d6f-ae28-4149-8985-0253177b67e1">



# Descritption du problème

. `NXDOMAIN`, signifie que le resolver DNS n'a pas trouver d'enregistrement de domaine au nom de `www.woodytoys.lab`

<img width="409" alt="Capture d’écran 2024-12-04 174308" src="https://github.com/user-attachments/assets/ec882dcb-8ad8-40f6-b405-94d1263e5ec1">


. named-checkconf sur le serveur DNS :

<img width="410" alt="Capture d’écran 2024-12-04 180809" src="https://github.com/user-attachments/assets/d2c82121-ebd5-4f63-9bfa-c86cff881bd9">

Signifie que l'avertissement `forward first;` suggère d'utiliser `forward only;` pour éviter les tentatives de résolution locale.

. La répopnse du `netstat -nltpu` sur le SOA nous montre qur le service n'écoute que sur l'adresse local (127.0.0.1), ce qui signifie que les machines du réseau ne peuvent envoyer des requêtes DNS au serveur, car il ne vois que les requêtes venant de lui même 

<img width="408" alt="Capture d’écran 2024-12-04 185700" src="https://github.com/user-attachments/assets/624c6223-afb4-457a-b261-cd605b7e3a2a">




# Proposition de solution

. Aller dans le resolver on va ajouter le 'forward only' dans les zones

<img width="410" alt="Capture d’écran 2024-11-28 232140" src="https://github.com/user-attachments/assets/ceda41b4-5ca5-4a49-88eb-75782973a027">


. Sur le SOA ajouter l'adresse IP du soa dans le listen on()

<img width="410" alt="Capture d’écran 2024-12-04 194649" src="https://github.com/user-attachments/assets/8a4f0bbf-0a18-46c8-9aff-015856b07ce6">


# Affichage après correction

. `Ping www.woodytoys.lab `fonctionne

<img width="407" alt="Capture d’écran 2024-12-04 194752" src="https://github.com/user-attachments/assets/7aca31da-8ec1-4b6a-8acf-15fd55b09f6a">





