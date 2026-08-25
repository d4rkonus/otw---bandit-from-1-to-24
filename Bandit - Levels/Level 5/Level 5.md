----

Pasamos al siguiente nivel (nivel 5), este es el comando para iniciar sesión:

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG**

Empezamos listando el contenido de este directorio, y veremos esto:

![[Bandit - Levels/Level 5/Images - Level 5/1.jpg]]

El mismo directorio que en los casos anteriores, si nos metemos para ver que hay dentro:

![[Bandit - Levels/Level 5/Images - Level 5/2.jpg]]

Habrá un kilombo de archivos, la idea es buscar un archivo que tiene las siguientes características:

- Para empezar es un archivo
- No es ejecutable
- Tiene un tamaño de 1033 bytes

Para filtrarlo con un solo comando, nos basta con hacer lo siguiente:

![[Bandit - Levels/Level 5/Images - Level 5/3.jpg]]

Podemos ver que es el archivo **.file2** y para poder ver la contraseña, podemos aprovechar el comando anterior para concatenarlo con **xargs**.

![[Bandit - Levels/Level 5/Images - Level 5/4.jpg]]

