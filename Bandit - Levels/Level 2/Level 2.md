--------

Pasamos al siguiente nivel (nivel 2), este es el comando para iniciar sesión:

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **PK8fYLZg2hnHSz83plBL1iEPKdD3QToB**

Veremos este archivo que tiene un nombre particular, no solo tiene espacios, sino que tiene guiones al inicio i al final del texto.

![[Bandit - Levels/Level 2/Images - Level 2/1.jpg]]

Podemos ver el contenido de este tipo de archivos, usando **cat** de esta forma:

![[Bandit - Levels/Level 2/Images - Level 2/2.jpg]]

También podemos decirle que nos muestre todo lo que contiene el archivo que comienza con las letras **sp**: 

![[Bandit - Levels/Level 2/Images - Level 2/3.jpg]]

También podemos ver el contenido del archivo, si añadimos la ruta absoluta del archivo:

![[Bandit - Levels/Level 2/Images - Level 2/4.jpg]]

