------

Pasamos al siguiente nivel (nivel 23), este es el comando para iniciar sesión:

```bash
ssh bandit23@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es:  **gKXDTAXnIz30BxiPjRZ2uqutUlPZrBsw**

Este nivel es parecido al anterior, nos dirigimos a la tarea cron de *bandit24*:

![[Bandit - Levels/Level 23/Images - Level 23/1.jpg]]

Nos aparece una ruta hacia un archivo que es el que se ejecuta a cada rato:

![[Bandit - Levels/Level 23/Images - Level 23/2.jpg]]

Este código revisa todos los archivos (excepto los archivos especiales) que están dentro de **/var/spool/$myname/foo**, revisa quien es el propietario de cada archivo y si encuentra alguno de *bandit23*, ejecuta el archivo para después borrarlo.

Ahora proseguimos, nos creamos un directorio temporal donde poder trabajar mejor:

![[Bandit - Levels/Level 23/Images - Level 23/3.jpg]]

Ya sabemos que en el directorio **/var/spool/$myname/foo** se ejecutarán todas las instrucciones, pues lo que haremos será crear un archivo que podamos meter dentro y que nos chive la contraseña:

![[Bandit - Levels/Level 23/Images - Level 23/4.jpg]]

Le pediremos que copie la contraseña del siguiente nivel a un archivo temporal que haremos ahora.

![[Bandit - Levels/Level 23/Images - Level 23/5.jpg]]

Le añadimos todos los permisos para no tener problemas después:

![[Bandit - Levels/Level 23/Images - Level 23/6.jpg]]

Metemos el archivo dentro del directorio de antes para que se ejecute automáticamente:

![[Bandit - Levels/Level 23/Images - Level 23/7.jpg]]

Esperamos unos minutos y ya tendremos la contraseña:

![[Bandit - Levels/Level 23/Images - Level 23/8.jpg]]

