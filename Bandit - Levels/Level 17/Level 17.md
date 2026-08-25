-----

Pasamos al siguiente nivel (nivel 17), este es el comando para iniciar sesión:

```bash
ssh bandit17@bandit.labs.overthewire.org -p 2220
```


En este caso, no tendremos contraseña para iniciar sesión en el siguiente nivel, sino que tendremos una clave privada que copiaremos a nuestro equipo:

![[Bandit - Levels/Level 17/Images - Level 17/1.jpg]]

Ahora añadimos los permisos para no tener problemas:

```bash
sudo chmod +x 600 file
```


Con esto hecho, solo nos queda usar la clave privada para iniciar sesión en *bandit17*:

```bash
ssh -i file bandit17@bandit.labs.overthewire.org -p 2220
```



