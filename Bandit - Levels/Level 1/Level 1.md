-----

Pasamos al siguiente nivel (nivel 1), este es el comando para iniciar sesión:

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR** 

En este caso, tenemos que mostrar el contenido de un archivo cuyo nombre es literalmente un guión --> **-** 

No podremos mostrar el contenido de forma normal, porque Linux pensaria que ese guión es para añadir algún carácter especial al comando para mostrar el contenido.

![[Bandit - Levels/Level 1/Images - Level 1/1.jpg]]

Para mostrar la contraseña, podemos hacerlo de varias formas: 

- Podemos usar la ruta absoluta del archivo:

![[Bandit - Levels/Level 1/Images - Level 1/2.jpg]]

- Podemos mostrar la contraseña, como si el archivo que la almacena fuera un ejecutable. Algo así como si quisiéramos ejecutar el archivo, pero ponemos un **cat** al inicio del comando:

![[Bandit - Levels/Level 1/Images - Level 1/3.jpg]]

 

