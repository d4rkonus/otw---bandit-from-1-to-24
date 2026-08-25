----

Pasamos al siguiente nivel (nivel 6), este es el comando para iniciar sesión:

```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **pXa26xhMWaC2SvDotA4r9EgZkul0eSBW**

Nos dice que el archivo que tiene las siguientes características:

- Se sitúa en una ruta cualquiera del sistema, es decir, a saber donde esta
- El usuario bandit7 es el propietario del archivo
- El grupo perteneciente de este archivo es el bandit6
- Su peso es de 33 bytes

Con estos datos, podemos encontrar el archivo de esta forma:

![[Bandit - Levels/Level 6/Images - Level 6/1.jpg]]

Resulta ser el archivo **bandit7.password**, y para ver su contenido, podemos jugar con **xargs**:

![[Bandit - Levels/Level 6/Images - Level 6/2.jpg]]

