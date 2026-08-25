----

Pasamos al siguiente nivel (nivel 11), este es el comando para iniciar sesión:

```bash
ssh bandit11@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro**

Podemos ver que el contenido de archivo esta modificado con los caracteres cambiados de orden.

![[Bandit - Levels/Level 11/Images - Level 11/1.jpg]]

Están desplazados 13 posiciones, lo que haremos será usar **tr** para devolver las letras a su posición original y recuperar la contraseña:

![[Bandit - Levels/Level 11/Images - Level 11/3.jpg]]






