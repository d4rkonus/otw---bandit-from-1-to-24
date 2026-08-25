------

Pasamos al siguiente nivel (nivel 20), este es el comando para iniciar sesión:

```bash
ssh bandit20@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es:  **4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA**

Al acceder al nivel, veremos que hay un binario algo extraño, parece que tiene permisos SUID.

![[Bandit - Levels/Level 20/Images - Level 20/1.jpg]]

Este binario se conecta al puerto dado del mismo localhost por TCP. Si recibe la misma contraseña correcta desde el otro lado, mostrará la contraseña para el siguiente nivel.

![[Bandit - Levels/Level 20/Images - Level 20/2.jpg]]

Con este comando, le pasamos la contraseña de este nivel actual y lo ponemos en escucha por el puerto **1234** del localhost. Esto lo hacemos en una terminal diferente.

![[Bandit - Levels/Level 20/Images - Level 20/3.jpg]]

Y desde la terminal principal, ejecutamos el binario con el mismo puerto, la contraseña que nos aparecerá será de *bandit20*:

![[Bandit - Levels/Level 20/Images - Level 20/4.jpg]]

La contraseña para el siguiente nivel es la siguiente:

![[Bandit - Levels/Level 20/Images - Level 20/5.jpg]]


