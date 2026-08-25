----

Pasamos al siguiente nivel (nivel 13), este es el comando para iniciar sesión:

```bash
ssh bandit13@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **qQYQiHOBPR8zR61qxYqX45quvihF2uzk**

----

En este nivel, jugaremos con claves privadas:

![[Bandit - Levels/Level 13/Images - Level 13/1.jpg]]

Aquí podemos ver el contenido:

![[Bandit - Levels/Level 13/Images - Level 13/2.jpg]]

Podemos intentar modificar el archivo, pero estamos reestringidos a solo los permisos básicos:

![[Bandit - Levels/Level 13/Images - Level 13/3.jpg]]

Si intentamos iniciar sesión como el usuario **bandit 14** desde la sesión actual con la clave privada:

![[Bandit - Levels/Level 13/Images - Level 13/4.jpg]]

No podremos iniciar sesión por falta de permisos, así que para solucionarlo, nos copiamos toda la clave privada y nos la llevamos a nuestro equipo físico donde realizar la conexión:

![[Bandit - Levels/Level 13/Images - Level 13/8.jpg]]

Usaremos este comando para copiarnos la clave desde nuestro equipo:

![[9.jpg]]

![[10.jpg]]

Le añadimos los permisos necesarios para usar la clave privada:

![[11.jpg]]


Ahora ejecutamos este comando: 

```bash
ssh bandit14@bandit.labs.overthewire.org -p 2220
```


![[12.jpg]]


![[13.jpg]]


aaWecNkG4FhxJQxz07uiwzVP6bJiYS65

pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7