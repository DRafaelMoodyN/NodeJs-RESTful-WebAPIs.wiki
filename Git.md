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

Finalizar una rama de caracteristica (feature finish) esto hara un merge la rama develop y la eliminara <br>
git flow feature finish feature_name

Iniciar una rama de lanzamiento (release branch), una ves terminado varias caracteristicas y estas listo para una nueva version
crear una rama de lanzamiento, esto permite hacer pruebas finalez y ajustes antes de liberar ajustes antes que se libere la nueva version <br>

fit flow release start 1.0.0

Finalizar la rama de lanzamiento (release finish), esto hace los siguiente: <br>
1. Fusiona la rama release/1.0.0 en o main.
2. Fusiona la rama release/1.0.0 en develop
3. Crear un etiqueta tag para la nueva version en main
4. Elimina la rama de lanzamiento

git flow release finish 1.0.0

Crear un rama de correcion urgente (hotfix/1.0.1) donde se solucionan los problemas <br>

git flow hotfix start 1.0.1

Finalizar la rama de correciones,este comando hace lo siguiente: <br>

1. Fusiona la rama hotfix/1.0.1 en master y develop.
2. Crea una nueva etiqueta en master para la versión 1.0.1.
3. Elimina la rama hotfix/1.0.1.

git flow hotfix finish 1.0.1

Pushingal repositorio remoto
git push origin develop
git push origin master
git push origin --tags

![image](https://github.com/user-attachments/assets/8449f586-6515-4dff-9ffa-3c4e382705e8)


