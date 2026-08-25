----

Pasamos al siguiente nivel (nivel 9), este es el comando para iniciar sesión:

```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl**

Miramos el contenido del directorio actual:

![[Bandit - Levels/Level 9/Images - Level 9/1.jpg]]


Y veremos el mismo archivo, pero en este caso solo una parte del contenido es legible y también nos dicen que para encontrarlo, debemos filtrar por unos caracteres repetidos que son símbolos de igualdad --> === 

Podemos comprobar que la mayoría del contenido del archivo no es legible por esto: 

![[Bandit - Levels/Level 9/Images - Level 9/2.jpg]]

Para ver la contraseña, usaremos **strings** para poder ver solo aquellos caracteres que sean legibles y usaremos **grep** para filtrar por lo símbolos de igualdad.

![[Bandit - Levels/Level 9/Images - Level 9/3.jpg]]

