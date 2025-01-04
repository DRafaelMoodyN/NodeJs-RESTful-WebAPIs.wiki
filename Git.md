# git flow init

Que es git flow init?
Modelo de ramificacion, utilizado para proyectos que tienen un ciclo de vida programado y para la mejor practica de devOps.

Como funciona?
Este flujo utiliza 2 ramas para registrar el historial del projecto, la rama main de version oficial y develop rama de integracion,
tambien es conveniente etiquetar todas las confirmaciones con un numero de version
 
Cada nueva caracteristica debe residir en su propia rama (feature), cuando la caracteristica esta completa debe fusionarse con
develop, las ramas generalmente se crean apartir de develop

## Implementacion

Creacion del flujo <br>
git flow init

Creacion de una rama de funciones <br>
git flow feature start feature_name

Terminar el proceso <br>
git flow feature finish feature_name

![image](https://github.com/user-attachments/assets/8449f586-6515-4dff-9ffa-3c4e382705e8)


