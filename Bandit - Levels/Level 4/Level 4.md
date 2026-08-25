------

Pasamos al siguiente nivel (nivel 4), este es el comando para iniciar sesión:

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq**

Empezamos listando el contenido del directorio actual, y veremos que hay un directorio llamado **inhere**, igual en el caso anterior:

![[Bandit - Levels/Level 4/Images - Level 4/1.jpg]]

Si listamos el contenido del directorio, veremos que hay muchos archivos y en este caso, debemos buscar aquel archivo que sea humanamente legible:

![[Bandit - Levels/Level 4/Images - Level 4/2.jpg]]

Podemos usar el comando **file** para que nos diga el tipo de archivo dentro de este mismo directorio:

![[Bandit - Levels/Level 4/Images - Level 4/3.jpg]]

Parece ser que el archivo **-file07**, el que es humanamente legible:

![[Bandit - Levels/Level 4/Images - Level 4/4.jpg]]

