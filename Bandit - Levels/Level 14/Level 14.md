----

Pasamos al siguiente nivel (nivel 14), este es el comando para iniciar sesión:

```bash
ssh bandit14@bandit.labs.overthewire.org -p 2220
```

La contraseña para iniciar sesión es:  **aaWecNkG4FhxJQxz07uiwzVP6bJiYS65**

---

Este nivel va a ser muy rápido y sencillo de terminar, primero nos situamos dentro del archivo donde se guarda la contraseña de *bandit14*:

![[Bandit - Levels/Level 14/Images - Level 14/1.jpg]]

Ahora nos ponemos en escucha con **netcat** por el puerto 30000 del localhost, cabe decir que justo después de ejecutar el comando, nos pedirá la contraseña de antes, por eso mismo hay que usar el **cat**:

![[Bandit - Levels/Level 14/Images - Level 14/2.jpg]]

Así de sencillo es conseguir la contraseña.
