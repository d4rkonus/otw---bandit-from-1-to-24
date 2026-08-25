--------

Pasamos al siguiente nivel (nivel 8), este es el comando para iniciar sesión:

```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **VR1ljMayciFxbnUokuQMJFw6QC9VKtub**

Miramos el contenido del directorio actual de trabajo:

![[Bandit - Levels/Level 8/Images - Level 8/1.jpg]]

Hay un solo archivo en el que hay MUCHO texto, además se repite y la idea es encontrar la contraseña única dentro de todo este kilombo.

Para filtrar únicamente por la contraseña única en el archivo, usaremos **uniq -u**, esto filtrará por aquel elemento o cadena de texto que sea único dentro de todo el archivo:

![[Bandit - Levels/Level 8/Images - Level 8/2.jpg]]


