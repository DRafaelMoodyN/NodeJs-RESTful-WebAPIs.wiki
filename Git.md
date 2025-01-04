# git flow init

Que es git flow init?
Modelo de ramificacion, utilizado para proyectos que tienen un ciclo de vida programado y para la mejor practica de devOps.

Como funciona?
Este flujo utiliza 2 ramas para registrar el historial del projecto, la rama main de version oficial y develop rama de integracion,
tambien es conveniente etiquetar todas las confirmaciones con un numero de version
 
Cada nueva caracteristica debe residir en su propia rama (feature), cuando la caracteristica esta completa debe fusionarse con
develop, las ramas generalmente se crean apartir de develop

## Implementacion

Inicializar, este comando configura las ramas predeterminadas como master y develop <br>
git flow init <br>

Te pedira que confirmes o modifiques los nombres de las ramas principales
1. Master branch: master (esto es donde irá el código de producción).
2. Develop branch: develop (donde se desarrollan nuevas características).
3. Feature branches prefix: feature/ (las ramas de características tendrán este prefijo).
4. Release branches prefix: release/ (las ramas de liberación tendrán este prefijo)
5. Hotfix branches prefix: hotfix/ (las ramas de corrección urgente tendrán este prefijo)

Crear una rama de caracteristicas (feature branch) basada en la rama develop <br>
git flow feature start feature_name

Finalizar una rama de caracteristica (feature finish) <br>
git flow feature finish feature_name



![image](https://github.com/user-attachments/assets/8449f586-6515-4dff-9ffa-3c4e382705e8)


