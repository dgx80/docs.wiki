# Service
output d'un service
sudo journalctl -fu service_name

# Output

```bash
#output with newline
echo "string"
#output without newline
echo -n "string"

```
## add color in output

pour le output
https://siongui.github.io/2016/02/18/makefile-echo-color-output/

pour les couleurs
https://misc.flogisoft.com/bash/tip_colors_and_formatting

# Environment

* ses variables d'environment

```bash
printenv
export
```

* info sur les utilisateurs

```
id
id www-data
id root
````

# Divers

* copier remote server to local machine, rouler cette commande de votre poste
```
scp -r -p blabla.hostname.com:/var/www/mon_site/test.log /c/web/mon_site/test.log
````

* envoyer un fichier sur un server remote
```
scp -r -p /c/web/mon_site/test.log blabla.hostname.com:/var/www/mon_site/test.log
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

* voir un log live s'appender

```
tail -f /path/thefile.log
```

* fonction pour appliquer des action sur des ligne [réference](https://openclassrooms.com/courses/la-commande-sed)

```bash
#* delete de 4 a 7
sed '4,7 d' test.txt
```

* get d'une colonne 
```bash

ls -la | awk {'print $3'}

root
root
root
root

```
# Processus

* voir les process

```
top
```

* tuer un process

```
kill pid
```

# Permissions

* changer les permissions  (ceci ajoute le w a group)  (ugo = user group o)
```
chmod g+w
```

* output permission
stat -c "%a" /etc/cron.d/file

# Diff

* différence entre deux fichiers

```
diff file1 file2
```
	

# Recherche

* chercher

```
find -name machin
```

* chercher dans un fichier

```bash
grep 'word' filename
//recurcif
grep -ir 'my_word' /home/www/my_site/app/config/
```

# Cron

* pour les cron process aller dans:     [reference](http://crontab.guru/)

```bash
cd /etc/cron.d 
```
* consulter les spool

```bash
cd /var/spool
```

* edit les crontab

```bash
#root
sudo crontab -e
#www-data
sudo crontab -u www-data -e
```

# Current file openned

```bash
lsof
```

# sudoers

```bash
sudo visudo
```

# Ip

```bash
host ip or hotname
```

```bash
dig ip or hostname
```

# WhereIs

pour trouver le path d'une commande

```bash
whereis java
```

# Afficher nom de la branche Git  (comme dans GitBash)

[reference web](http://askubuntu.com/questions/730754/how-do-i-show-the-git-branch-with-colours-in-bash-prompt)

dans ```~/.bashrc``` ajoutez

```bash
parse_git_branch() {
     git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1="\u@\h \[\033[32m\]\w\[\033[33m\]\$(parse_git_branch)\[\033[00m\] $ "
```

## rediriger un output

* pour rediriger un output en tant que www-data
```bash
sudo -u www-data echo patate 1> >(sudo -u www-data tee -a /var/log/monfichier.log) 2> >(sudo -u www-data tee -a /var/log/monfichier_err.log)
```

## Path courant
Dans un script pour avoir le path courant

```
#ceci donne un path réel alors si je suis dans un lien symbolique ca va changer le contexte
# /home/user/dev/scripts/
$(dirname $(realpath $0))
# ceci va donner le path pour ce rendre a l'endroit
# exemple si je call le script dans mon projet ca retourne
# vendor/cie/proj/scripts
$(dirname $0)

# solution ultime pour le path du script courant
currentPath=$(dirname "${BASH_SOURCE[0]}")
```

# TAR
pour unzipper un *.tar.gz en une passe

```bash
# le contenu sera dans /tmp/myname/s
tar -C /tmp/myname -zxvf /tmp/myfile.tar.gz
```