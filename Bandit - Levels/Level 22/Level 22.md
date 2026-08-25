-----

Pasamos al siguiente nivel (nivel 22), este es el comando para iniciar sesión:

```bash
ssh bandit22@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es:  **RYUux2rHEm9tiXHmLFzuR7Vhx6AZQMEz**

Este nivel es casi lo mismo que el anterior, lo único que cambian los últimos pasos.

Para empezar, nos dirigimos al archivo donde se encuentra la tarea cron:

![[Bandit - Levels/Level 22/Images - Level 22/1.jpg]]

Podemos ver que hay un archivo que se ejecuta a cada rato, igual que antes.

![[Bandit - Levels/Level 22/Images - Level 22/2.jpg]]


Este código genera una cadena en hexadecimal del nombre del usuario que ejecuta el código, para después guardar la contraseña en un archivo con el mismo nombre en hexadecimal.

Para resolverlo es sencillo: 

- Creamos una variable con el nombre de *bandit23*
- Luego ejecutamos la instrucción que la pasa a hexadecimal
- Copiamos dicha cadena en hexadecimal y le aplicamos un **cat** a la ruta absoluta incluyendo el directorio *tmp*.

![[Bandit - Levels/Level 22/Images - Level 22/3.jpg]]


