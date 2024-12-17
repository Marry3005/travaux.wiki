# Commentaire
Dans la vidéo lorsque le fichier `.txt` ce créer il est en rouge car étant donné que mon code est lier à github il n'est pas encore push, c'est pour cela qu'il est en rouge. Aussi non une fois push il est en blanc.

J'ai eu quelque problème avec mon Pycharm mais j'ai quand même finis par réussir a le faire fonctionner.

# Lien vidéo 

https://1drv.ms/v/s!AnWtUTP1_NnmgagyiOAJLWPdn6LOWA?e=bvfKtW

# liens code tp6
https://github.com/Marry3005/travaux/blob/main/traceroute.py

commentaire:

-J'import la bibliothèque ` import re` pour effectuer les expressions régulière, c'est la chaine de caractère qui permet de définir une forme de texte que l'on souhaite chercher ou manipuler. Ici la chaine utiliser est la représentation des adresses IPv4 et IPv6. 

- `import argparse` permet de gérer les arguments passé en ligne de commande (-p pour afficher les résultats progressivement et -o pour enregistrer les résultats dans un fichier.

-Avec `argparse.ArgumentParser()` on va créer un objet qui gère les arguments passé en ligne de commande. `parser.add_argument()` permet d'ajouter les différents arguments que l'on veut traiter.

-`command = ["tracert", "-h", "5", "www.google.com"]`, cette commande permet de récupérer les sauts, ils seront limité à 5 grâce à `-h 5` et `www.google.com` est l'endroit jusqu'où le traceroute va devoir aller.

-`ip_pattern` recherche les adresse IPv4 `\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b` et IPv6 `(?:[a-fA-F0-9]{1,4}:){2,7}[0-9a-fA-F0-9]{1,4}\b`.

-Ensuite si l'ouverture de fichier est spécifié `-o`, alors le fichier est ouvert/créer en écriture `"w"`.

-`subprocess.Popen` est utiliser quand on souhaite lire la sortie ligne par ligne dans notre cas.

-Le `.strip()` est utiliser pour supprimer les espaces inutiles autour de chaque ligne.

- `ip_pattern.findall(line)` va rechercher toutes les correspondances d'adresse IP dans la ligne où il se trouve. Et si elles sont trouvée ils les affiches immédiatement (si `-p` activé) et les ajoutes au fichier (si `-o` activé)

-La ligne de commande pour effectuer l'exécution du programme est `python traceroute.py -p -o result_traceroute.txt`



# Aide de l'IA

J'ai utiliser chatgpt pour la commande permetant de retourner l'adresse IPv4 et IPv6, car au début si je ne mettais que l'adresse IPv4 ca me renvoyais des adresses qui n'était pas des IP. c'est pour cela que j'ai du rajouté la syntaxe IPv6.


