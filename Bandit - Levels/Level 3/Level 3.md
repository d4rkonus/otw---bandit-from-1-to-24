------

Pasamos al siguiente nivel (nivel 3), este es el comando para iniciar sesión:

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es: **7ZZ2LFrykP2xEyvBl4m3clcL7tGYJPME**

Empezamos listando los directorios, y veremos que hay uno llamado **inhere**:

![[Bandit - Levels/Level 3/Images - Level 3/1.jpg]]

Nos metemos dentro y veremos que tiene un archivo oculto que tenemos que leer:

![[Bandit - Levels/Level 3/Images - Level 3/2.jpg]]

En estos casos basta con decirle a **cat**, el nombre del archivo incluyendo los puntos del inicio: 

![[Bandit - Levels/Level 3/Images - Level 3/3.jpg]]

