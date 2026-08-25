-------

Pasamos al siguiente nivel (nivel 10), este es el comando para iniciar sesión:

```bash
ssh bandit10@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **B0s2khmbT9u0geKuOoVGW3JZKhndE3BG**

Miramos el contenido y veremos lo mismo:

![[Bandit - Levels/Level 10/Images - Level 10/1.jpg]]

El contenido del archivo está codificado en **base64**, es decir, la contraseña se muestra en un montón de caracteres entre letras, números y simbolos al final.

Podemos usar el propio comando de **base64** para decodificarlo y sacar la contraseña: 

![[Bandit - Levels/Level 10/Images - Level 10/2.jpg]]




