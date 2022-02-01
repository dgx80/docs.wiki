# Bon site

https://www.tutorialspoint.com/unix/if-fi-statement.htm
[site francais pour le bash](https://openclassrooms.com/courses/reprenez-le-controle-a-l-aide-de-linux/afficher-et-manipuler-des-variables)

# Commentaire personelle
J'utilise uniquement le Bash script et non le shell script, alors tout ce qui n'est pas compatible je le kick out de cette documentation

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
NC='\e[0m' # No Color
WHITE='\e[1;37m'
BLACK='\e[0;30m'
BLUE='\e[0;34m'
LIGHT_BLUE='\e[1;34m'
GREEN='\e[0;32m'
LIGHT_GREEN='\e[1;32m'
CYAN='\e[0;36m'
LIGHT_CYAN='\e[1;36m'
RED='\e[0;31m'
LIGHT_RED='\e[1;31m'
PURPLE='\e[0;35m'
LIGHT_PURPLE='\e[1;35m'
BROWN='\e[0;33m'
YELLOW='\e[1;33m'
GRAY='\e[0;30m'
LIGHT_GRAY='\e[0;37m'

# Background
On_Black='\033[40m'       # Black
On_Red='\033[41m'         # Red
On_Green='\033[42m'       # Green
On_Yellow='\033[43m'      # Yellow
On_Blue='\033[44m'        # Blue
On_Purple='\033[45m'      # Purple
On_Cyan='\033[46m'        # Cyan
On_White='\033[47m'       # White

```
* voici des fonctions qui écris des messages colorés

```sh
alert() {
    echo ${RED}$1${NC}
}

info() {
    echo ${GREEN}$1${NC}
}

alert "alert message"
echo "normal message"
info "success message"

```

# Include script

* pour inclure un script dans un autre [reference](http://stackoverflow.com/questions/17530141/how-to-include-a-file-containing-variables-in-a-shell-script)

```bash
source toto.sh
```

## Include relatif

Pour include avec le path reel a partir du script courant pour éviter des erreurs de context
```bash
REAL_PATH="$(realpath ${BASH_SOURCE[0]})"
CURRENT_PATH="$(dirname $REAL_PATH)"
```


# Variable

* affecter le resultat d'un commande dans une variable

```bash
result=$(cat file.txt)
```
## Array

```
strArgs="1 2 3 4 5"
declare -a myarray=($strArgs)
# count
count=${#myarray[@]}

#dynamic array 
ARRAY=()
ARRAY+=('foo')
ARRAY+=('bar')

#get in a function
function list.get()
{
    echo "${ARRAY[*]}"
}
# output as string
echo $(list.get)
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

# Boucle for

```bash
for element in ${myArray}
do
   echo "$element"
done
```
## Loop file in a directory

```bash
for file in /var/log/*.log
do
    echo $file
    source $file
done
```
# Debug

print last line in the callstack

```bash
debug() {
  echo "${BASH_SOURCE[1]##*/}:${FUNCNAME[1]}[${BASH_LINENO[0]}]" > /dev/tty
}
```

# String

## plusieurs astuce
https://hackaday.com/2022/01/26/linux-fu-bash-strings/

## replace
https://stackoverflow.com/questions/13210880/replace-one-substring-for-another-string-in-shell-script
```
#!/bin/bash
firstString="I love Suzi and Marry"
secondString="Sara"
echo "${firstString/Suzi/$secondString}"    
# prints 'I love Sara and Marry'
```