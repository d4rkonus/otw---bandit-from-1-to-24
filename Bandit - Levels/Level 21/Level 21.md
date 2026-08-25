----------

Pasamos al siguiente nivel (nivel 21), este es el comando para iniciar sesión:

```bash
ssh bandit21@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es:  **bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY**

Al iniciar este nivel, nos dirigimos a un directorio donde se almacenan archivos con tareas cron:

![[Bandit - Levels/Level 21/Images - Level 21/1.jpg]]

Nos centramos en aquella que es **bandit22**:

![[Bandit - Levels/Level 21/Images - Level 21/2.jpg]]

Hay un archivo que se ejecuta a cada rato y se almacena en **/usr/bin/cronjob.bandit22.sh**.

El archivo copia la contraseña de *bandit22* en una ruta temporal.

![[Bandit - Levels/Level 21/Images - Level 21/3.jpg]]

La solución es tan simple, como dirigirnos a dicha ruta y leer la contraseña:

![[Bandit - Levels/Level 21/Images - Level 21/4.jpg]]

