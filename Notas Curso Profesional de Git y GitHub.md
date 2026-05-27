# CURSO PROFESIONAL DE GIT Y GIB HUB

Contenido general del curso:

1. **Introdución a Git:** Conceptos basicos como, instalacion,configuracion y operaciones comues como: commits, branch, merge.
2. **Uso de GitHub**: Manejo de repositorios, manejo de pull request, resolucion de conflictos y mejores practicas para colaborar en proyectos
3. **Flujo de trabajo de Git y GitHub:** Como combinar Git con GitHub para un flujo de trabajo efectivo, estrategias de ramificacion y manejo de versiones
4. **Resolucion de problemas comunes:** Manejar errores, conflictos y otras dificultades que pueden surgir durante el uso de Git y GitHub

## **Introduccion a Git**

### _Comandos basicos:_

- **git status :** Informa sobre el estado actual del repositorio, cuales archivos se han modificado y cuales estan listos para confirmacion antes de subir a version, es decir cuales archivos se encuentran en el area de staging.
- **git init:** Crea un repositoriio local en tu maquina, en la carpeta donde estas ubicado, crea os archivos ocultos para el funcioamiento de git
- **git config:** Configura tu cuenta de git, puedes colocarte nombre de usuario, correo electronico entre otros valores globales, por ejemplo **git config global name.user**
  
- **git add . :** Agrega los archivos que estan preparados para ser confirmados (commit) al area de staging.
- **git commit :** Realiza los cambios en los archivos que se tocaron en las lineas que se modificaron , generando otra version y agrega un mensaje con la descripcio de los cambios que se realizaron
- **git restore :** Deshace los cambios y regresa al estado anterior, si se elimino un archivo que estaba en staging, el aplicar restore , devuelve a staging el archivo eliminado, si quieres quitarlo del area de staging se debe aplicar el comando git restore --staged "archivo".
- **git push  :** Sube los cambios a la rama remota de su interes, si no especifca rama sube los cambios a la rama main desde el origen o rama principal local , si especifica rama el comando seria , **git push origin rama_tal**
- **ssh_keygen -t ed25519 -C "comentario" :** Este comando se usa para generar una clave ssh, esto es como uno de los metodo de autenticacion exigido desde 13 agosto de 2021, otro metodo podria ser los token de autenticacion , esto parta confirmar quien esta subiendo los cambios, recordemos que estamos colaborando en un repositorio que es publico (t especifica el tipo de clave, la que se solicita es un tipo de algoritmo de clave publica que es segura. Y el falg -C se refiere a un comentario o etiqueta, por lo general el correo. Se generan dos claves una publica y otra privada, con la publica puedes compartirla con los servidores que quieres auteticarte la clave privada debe mantenerse en un lugar seguro y en secreto, cuando se genera la clave , te pregunta en donde la quieres guardar, tambien agrega otra capa de seguridad solicitando una frase que cifra las claves
- **git log :** Muestra el historial de cambios, quien los ha hecho y cuando se realizaron, muestra el hast unico que identifica a cada commit.
- **git show :** Muestra la informacion de un commit especifico, si se le suministra el hast del commit **git show hast**

#### Branch (Ramas minuto 58 del video)

Es una linea independiente de desarrollo EN TU REPOSITORIO, permite trabajar en nuevas caracteristicas, reparaciones o pruebas ,sin afectar tu rama principal
![Lineas de desarrollo, Ramas]("C:\Users\Admin\Pictures\ramas.png")

- **git branch "nombre_rama":** Crea una nueva rama con el nombre, nombre_rama
- **git checkout "nombre_rama":** Cambia a la rama => nombre_rama
- **git checkout -b "nueva_rama":** Con la flag -b se crea una nueva ramma y te lleva a trabajar en esa rama nueva inmediatamente.
- **git branch -d "nombre_rama":** Es el comando standart para eliminar ramas, cuando ya han sido fucionadas
- **git branch -D "nombre_rama"** Este comando es la version forzada del comando standart para eliminar ramas, puedo eliminar ramas que aun no han sido fucionadas, esto para prevenir que se borre trabajo por accidente (quede en el minuto 60 , es decir , una hora de video)
- **git merge ramaX :** Fusiona los cambios de la rama donde estoy ubicado con la ramaX.
- 
# modificando archivo fuera de la carpeta 


