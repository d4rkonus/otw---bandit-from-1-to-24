----

Pasamos al siguiente nivel (nivel 16), este es el comando para iniciar sesión:

```bash
ssh bandit16@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es:  **kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V**

En este punto, jugaremos con **nmap** para localizar puertos abiertos, esto lo hacemos para saber por donde recibiremos la contraseña para el siguiente nivel:

![[Bandit - Levels/Level 16/Images - Level 16/1.jpg]]

El comando que usaremos es: 

```bash
nmap -sV -p 31000-32000 localhost
```

![[Bandit - Levels/Level 16/Images - Level 16/2.jpg]]

Nos podemos centrar en el puerto **31790**, es con este puerto desde donde recibiremos la contraseña:

![[Bandit - Levels/Level 16/Images - Level 16/3.jpg]]

Y parece ser que nos devuelve una clave privada y no una contraseña.


