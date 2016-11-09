# Astuce Linux

* ses variables d'environment

```
printenv
export
```

* info sur les utilisateurs

```
id
id www-data
id root
````

* copier remote server to local machine, rouler cette commande de votre poste
```
scp test.dev.progi.com:/home/www/progirepair/app/logs/test.log /c/web/progirepair/app/logs/test.log
````

* pour se promener dans un gros fichier utiliser la commande, ca s'utilise comme vim

-N pour afficher les numero de ligne

```
less
```

* output une ligne à la fois ou plusieur a partir d'une ligne

```
head -n [noligne] [nomfichier] | tail -n 1
```

* fonction pour appliquer des action sur des ligne [réference](https://openclassrooms.com/courses/la-commande-sed)

```bash
#* delete de 4 a 7
sed '4,7 d' test.txt
```

* voir les process

```
top
```

* tuer un process

```
kill pid
```

* chercher

```
find --name machin
```
* changer les permissions  (ceci ajoute le w a group)  (ugo = user group o)
```
chmod g+w
```

* différence entre deux fichiers

```
diff file1 file2
```
	
* voir un log live s'appender

```
tail -f /path/thefile.log
```
