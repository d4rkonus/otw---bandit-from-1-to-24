----

Pasamos al siguiente nivel (nivel 12), este es el comando para iniciar sesión:

```bash
ssh bandit12@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **GROozWPO8QyN0mGrjUkID0WCYkZiQxrN**

El contenido del archivo está en formato de hexadecimal y tenemos que pasarlo a otro tipo de formato para poder sacar la contraseña.


![[Bandit - Levels/Level 12/Images - Level 12/1.jpg]]

En este caso, no podemos modificar o crear archivos o directorios para usar este archivo, así que copiamos su contenido a nuestra máquina:


![[Bandit - Levels/Level 12/Images - Level 12/2.jpg]]

Desde aquí, podremos trabajar.

![[Bandit - Levels/Level 12/Images - Level 12/3.jpg]]

Usaremos **xxd** para convertir datos hexadecimales a datos binarios para que lo podamos leer.

En este caso, veremos que es un archivo que se a comprimido muchas veces de forma contínua y para no tener problemas con los nombres, cambiamos el tipo de archivo a **gzip**. 

![[Bandit - Levels/Level 12/Images - Level 12/4.jpg]]


Usaremos este código en bash para sacar la contraseña, básicamente es para no estar descomprimiendo el archivo de forma manual:

```bash
#!/bin/bash

name_decompressed=$(7z l content.gzip | grep "Name" -A 2 | tail -n 1 | awk 'NF{print $NF}')
7z x content.gzip > /dev/null 2>&1

while true; do
        7z l $name_decompressed > /dev/null 2>&1

        if [ "$(echo $?)" == "0" ]; then
                decompressed_next=$(7z l $name_decompressed | grep "Name" -A 2 | tail -n 1 | awk 'NF{print $NF}')
                7z x $name_decompressed > /dev/null 2>&1 && name_decompressed=$decompressed_next
        else
                cat $name_decompressed; rm data* 2>/dev/null
                exit 1
        fi
done
```

Ahora tan sencillo como darle permisos de ejecución y ejecutar el código.

![[Bandit - Levels/Level 12/Images - Level 12/5.jpg]]


Bandit 13




Bandit 14

aaWecNkG4FhxJQxz07uiwzVP6bJiYS65