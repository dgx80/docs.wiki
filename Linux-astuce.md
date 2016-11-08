# Astuce Linux

## Environment

```
printenv
export
```

# id

* id sur l'utilisateur

```
id
````

copier remote server to local machine, rouler cette commande de votre poste

## less

pour se promener dans un gros fichier utiliser la commande, ca s<utilise comme vim
-N pour afficher les numero de ligne

## scp

```
scp test.dev.progi.com:/home/www/progirepair/app/logs/test.log /c/web/progirepair/app/logs/test.log
````

* output une ligne à la fois ou plusieur a partir d'une ligne

```
head -n [noligne] [nomfichier] | tail -n 1
```
		
## sed 

(fonction pour appliquer des action sur des ligne) https://openclassrooms.com/courses/la-commande-sed
* delete de 4 a 7
```
sed '4,7 d' test.txt
```

Linux
	//voir les process
		top
	kill pid
	find . machin
	chmod g+w  (ceci ajoute le w a group)  (ugo = user group o)
	diff deux fichier
	
	tail live
	tail -f /path/thefile.log
