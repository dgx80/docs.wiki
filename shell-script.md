# Bon site

https://www.tutorialspoint.com/unix/if-fi-statement.htm
[site francais pour le bash](https://openclassrooms.com/courses/reprenez-le-controle-a-l-aide-de-linux/afficher-et-manipuler-des-variables)

# Header

Ici le ```set -e``` veut dire que le script retourne une erreur si jamais une commande intercepte une erreur. Donc le script est aborted et retourne 1


```sh

#!/bin/sh

set -e

```

# Exécution

* Il faut les droits pour exécuter

```bash

chmod u+x my_script.sh

```

* rouler la commande avec sh

```bash

sh my_script.sh

```

# IF

si un fichier existe

```sh

if [ -f file ]; then
  echo "file exists"
fi

if [ -d dir ]; then
  echo "dir exists"
fi

```

* string comparaison

Sourcesystem="ABC"

```bash

if [ "$Sourcesystem" = 'XYZ' ]; then 
    echo "Sourcesystem Matched" 
else
    echo "Sourcesystem is NOT Matched $Sourcesystem"  
fi;
```

-eq use for integer

# Error code

Quand vous retourné un code d'erreur

```sh
exit 1
```

Vous pouvez vous debugger en exécutant votre script et faire un afficher le code d'erreur

```bash
sh my_script.sh
echo $?
```

# Fonction

petit exemple simple d'un appelle de fonction avec un argument

```sh
my_function() {
    # les argument sont invoqué comme ceci
    echo $1
}

my_function "salut"

```

# Couleur

* on initialise des variables de couleurs

```sh
red=`tput setab 1`
green=`tput setab 2`
#utiliser pour remettre le style normal après la coloration
reset=`tput sgr0`
```
* voici des fonctions qui écris des messages colorés

```sh
alert() {
    echo ${red}$1${reset}
}

info() {
    echo ${green}$1${reset}
}

alert "alert message"
echo "normal message"
info "success message"

```

# Include script

* pour inclure un script dans un autre [reference](http://stackoverflow.com/questions/17530141/how-to-include-a-file-containing-variables-in-a-shell-script)

```bash
#include this script
. ./library.sh
```

# Variable

* affecter le resultat d'un commande dans une variable

```bash
result=$(cat file.txt)
```

# Valider les permissions

[reference](http://unix.stackexchange.com/questions/97644/how-to-inspect-group-permissions-of-a-file)

```bash
result=$(stat -c "%a" $1)
if [ "$result" -eq "700" ]; then
    echo "yes"
else
    echo "no"
fi
```