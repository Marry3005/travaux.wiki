# Identification du problème

le client n'arrive pas à accéder au domaine www.woodytoys.lab

<img width="346" alt="Capture d’écran 2024-11-28 220310" src="https://github.com/user-attachments/assets/ea10ca91-407c-4cd3-afd0-2c06f3cc831b">



# Collecte des symptômes

. nslookup www.woodytoys.lab, pour examiner l'erreur 

<img width="346" alt="Capture nslookup 2024-11-28 220310" src="https://github.com/user-attachments/assets/6e653cc2-faa2-4187-80ac-36481a9c916c">

. On réeffectue un ping et on voie qu'il y a une nouvelle erreur, on fait donc un nslookup www.woodytoys.lab 

<img width="412" alt="Capture SERVFAIL 2024-11-28 221304" src="https://github.com/user-attachments/assets/01d17450-2d66-4b56-b15f-5d1678e0ba13">



# Descritption du problème

. Pour la première erreur NXDOMAIN, effectuer un named-checkconf on peut voir qu'il manque le 'forward only' dans les zones 

<img width="506" alt="Capture named 2024-11-28 220450" src="https://github.com/user-attachments/assets/656ea19f-9f1b-44e7-90af-3f354d8dfedc">


. Une fois le named-checkconf résolu on fait un named-checkzone et on observe qu'il y a quelque problème 

<img width="410" alt="Capture d’écran 2024-11-28 221028" src="https://github.com/user-attachments/assets/922d4ace-35a4-49a5-828d-d9172e15a75f">

. On va alors ce diriger dans le named.conf et on peut voir qu'il manque l'adresse IP du soa dans le listen on()

<img width="409" alt="Capture d’écran 2024-11-28 223641" src="https://github.com/user-attachments/assets/8507dee1-ec49-45c6-ae62-bf13d95c363d">



# Proposition de solution

. Aller dans le resolver on va ajouter le 'forward only' dans les zones

<img width="410" alt="Capture d’écran 2024-11-28 232140" src="https://github.com/user-attachments/assets/ceda41b4-5ca5-4a49-88eb-75782973a027">


. Sur le SOA ajouter l'adresse IP du soa dans le listen on()

<img width="409" alt="Capture d’écran 2024-11-29 174234" src="https://github.com/user-attachments/assets/8ab074df-60f4-426c-ba36-4a5e832dc169">




