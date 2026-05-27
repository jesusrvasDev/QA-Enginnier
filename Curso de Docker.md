# CURSO DE DOCKER
*Dockerfile:* 
Imagina que quieres compartir una receta de un pastel con un amigo, pero quieres garantizar que, sin importar en qué cocina lo prepare, le quede exactamente igual al tuyo. No basta con decirle "hornea la masa"; tienes que decirle qué horno usar, a qué temperatura, qué marca de harina comprar y hasta el tamaño del molde.

Eso, en el mundo del software, es lo que hace un Dockerfile.

## 1. ¿QUÉ ES UN DOCKERFILE?
Un Dockerfile es un archivo de texto plano, sin extensión, que contiene una lista de instrucciones secuenciales. Estas instrucciones le dicen a Docker cómo construir una Imagen.

Si Docker fuera una construcción:

- **Dockerfile**: Es el plano arquitectónico.
- **Imagen**: Es la casa ya construida (estática).
- **Contenedor**: Es la casa con gente viviendo dentro (la aplicación ejecutándose).

### 1.1 ¿Para qué se utiliza?
Se utiliza para automatizar la creación de entornos de software. En lugar de instalar manualmente una base de datos, un lenguaje de programación y librerías en un servidor, el Dockerfile lo hace por ti de forma programada.

**Casos de uso:**

- **QA (Quality Assurance):** Correr un entorno de pruebas identico al sevidor de desarrollo y de producción, puedes instalar selium greep para correr pruebas automaticas, simular servicios 
- **DevOps:** Para hacer integraciones con CI/CD , github action, gitLab , CI, Jenkins, se puede desplegar aplicaciones en la nube en segundos , escalar aplicaciones facilmente , por ejemplo podrías tener 10 contenedores de una API
- **Desarrollo de software:** El uso de contenedores nos evita el clasico, *"En mi maquina si funciona"*, se pueden montar entornos completos, backend en nodeJS , bases de datos en Posgres, frontend en Reac , todo con Docker Compose


**Comandos comunes en un Dockerfile:**
- **FROM:** Define la base (ej. "Usa Python 3.9").
- **WORKDIR:** Establece la carpeta de trabajo.
- **COPY**: Pasa tus archivos locales al contenedor.
- **RUN:** Ejecuta comandos (ej. "Instalar dependencias").
- **CMD:** El comando final que arranca tu aplicación.

### 1.2 Importancia: ¿Por qué debería importarte?
La magia del Dockerfile reside en resolver el famoso problema: "En mi máquina sí funciona".

- *Reproducibilidad:* Si el Dockerfile funciona hoy en tu laptop, funcionará igual en el servidor de la empresa o en la nube.
- *Control de Versiones:* Al ser un archivo de texto, puedes subirlo a GitHub. Si algo falla, puedes ver quién cambió qué línea del entorno.
- *Ligereza:* No necesitas enviar gigabytes de una "máquina virtual". Solo envías el Dockerfile (que pesa unos pocos KB) y el sistema construye el entorno en segundos.

### 1.3 ¿Es común usarlo?
Absolutamente sí. Se ha convertido en el estándar de la industria. Si trabajas en desarrollo de software moderno (DevOps, Cloud, Backend, Data Science), es casi seguro que te toparás con uno.

### 1.4 Casos de uso comunes:
- *Microservicios:* Cuando tienes 20 aplicaciones pequeñas que deben comunicarse entre sí, cada una con su propio Dockerfile.
- *Integración Continua (CI/CD):* Los servidores de Google o Amazon leen tu Dockerfile para probar tu código automáticamente antes de lanzarlo.
- *Entornos de Desarrollo:* Para que un programador nuevo no pierda dos días configurando su computadora; solo ejecuta el Dockerfile y ya tiene todo listo para trabajar.
- *Escalado:* Si tu aplicación tiene mucho tráfico, puedes usar el Dockerfile para crear 100 "copias" iguales de tu servidor en cuestión de segundos.

### 1.5 Ejecución Secuencial 

Docker lee el archivo desde la primera línea (que suele ser FROM) hasta la última. Cada instrucción válida crea una nueva capa en la imagen resultante.
#### 1.5.1  La importancia del Orden y el Caché.
*Docker es inteligente:* **Si no has cambiado una línea** del Dockerfile, reutiliza el resultado de la ejecución anterior (el caché).**Si cambias una línea:** Docker invalidará el caché de esa línea y de todas las que sigan.

### 1.5.2 Estrategia:
 Por eso, siempre ponemos lo que menos cambia al principio (como instalar dependencias) y lo que más cambia al final (como tu código fuente).
 
 **Ejemplo práctico:**
 Si comparamos estas dos órdenes, la segunda es mucho más eficiente:
 
 *Orden Ineficiente* 
 1. COPY . . (Copia todo el código)
 2. RUN npm install
 3. EXPOSE 8080
 
 *Orden Optimizado (Recomendado)*
 1. COPY package.json . (Solo el archivo de dependencias)
 2. RUN npm install
 3. COPY . . (Copia el resto del código)
 
 ¿Por qué? En el optimizado, si cambias un archivo de texto de tu app pero no agregaste librerías nuevas, Docker saltará directamente al paso 3, ahorrándote minutos de instalación.
 
 ### 1.5.3 Comandos de "Configuración" vs "Ejecución"
 Es vital distinguir que no todos los comandos "corren" en el mismo momento:
 **RUN:** Se ejecuta durante la construcción (build) de la imagen.
 **CMD / ENTRYPOINT:** No se ejecutan al construir, sino que definen qué comando se ejecutará cuando el contenedor se inicie. Solo el último CMD de tu archivo tendrá efecto.

## 2. COMANDOS DE DOCKERFILE SIGNIFICADO
- **FROM**: Especifica la imagen base desde la cual se construira la nueva imagen.

- **RUN**: Ejecuta comandos dentro del contenedor durante el proceso de construcción de la imagen.

- **COPY** y **ADD**: Copian archivos y directorios desde el sistema de archivos local a la imagen.

- **WORKDIR**: Establece el directorio de trabajo para los comandos **RUN, CMD, ENTRYPOINT, COPY y ADD** que siguen el dockerfile.

- **EXPOSE**: Expone puertos en los contenedores basados en la imagen.

- **CMD** y **ENTRYPOINT**: Especifican el comando predeterminado a ejecutar cuando se inicie un contenedor basado en la imagen. 

## 3. COMANDOS PARA GESTIONAR LAS IMAGENES

- **docker images:**  Lista todas las imagenes disponibles en docker

- **docker run:** Inicia la ejecución del contenedor, se debe especificar flags, por ejemplo **docker run it -d -name mi-ubuntu ubuntu** , donde:
    - **it:** Significa modo iterctivo con docker, por medio de consola
    - **d:** Modo detaeched (modo desacoplado) segúndo plano, se ejecuta en segundo plano sin necesidad de interacción directa con el usuario o estar atado a una ventana de terminal abierta   
    - **-name:** Nombre que le coloco al contenedor que estoy creando (mi_ubuntu)
    - **ubuntu:** Nombre de la imagen base con la que se construira el contenedor

- **docker rmi (ID de la imagen/nombre de la Imagen):**  Elimina la imagen especificada con ID/nombre

- **docker system prune:** docker prune elimina automáticamente los recursos de Docker que ya no están en uso, como contenedores detenidos, redes sin conexión, imágenes colgantes y volúmenes no utilizados, con el fin de liberar espacio en disco y optimizar el sistema. Este comando ayuda a limpiar el entorno de Docker y se puede utilizar con diferentes especificadores para enfocar la limpieza en tipos de recursos específicos.

     ###### ¿Qué recursos elimina docker prune?
  - Contenedores: Elimina los contenedores que se han detenido. 
  - Redes: Borra las redes que no están siendo utilizadas por ningún contenedor.   
  - Imágenes: Elimina las imágenes que no están asociadas a ningún contenedor. Con el comando docker system prune -a, se pueden eliminar todas las imágenes no utilizadas, no solo las "colgantes". 
  - Volúmenes: Elimina volúmenes no utilizados. Por defecto, borra solo los volúmenes anónimos, a menos que se use la opción -a o --all. 
  - Caché de compilación: Elimina el caché de compilación no utilizado. 
    ###### Comandos relacionados
  - *docker system prune:* Realiza una limpieza general de todos los recursos no utilizados mencionados anteriormente. 
  - *docker container prune:* Elimina solo los contenedores detenidos. 
  - *docker network prune:* Elimina solo las redes no utilizadas. 
  - docker image prune: Elimina solo las imágenes no utilizadas. 
  - docker volume prune: Elimina solo los volúmenes no utilizados. 
    ###### Consideraciones importantes
  - *Uso con precaución:* docker prune puede eliminar accidentalmente recursos importantes, especialmente en entornos de producción. 
  - *Confirmación:* Por defecto, el comando solicita confirmación antes de borrar los recursos. 
  - *Limpieza forzada:* Puede usar la bandera -f o --force para saltarse la pregunta de confirmación. 


### *CICLO DE VIDA DE UN CONTENEDOR*

#### - *Creacion del contenerdor:*

- **docker run:** Crea y ejecuta un contenedor , la estructura del comando es:

##### **docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]**	

##### EJEMPLO: ESTE ES EL COMANDO QUE USE PARA CREAR UN CONTENEDOR DE POSTGRES

**docker run -d --name jesusrvas -e POSTGRES_PASSWORD=123456 -e POSTGRESQL_POSTGRES_PASSWORD=123456 bitnami/postgresql**

#### - *Durante la ejecucion de un contenedor:*

- **docker ps:** Muestra los contenedores que se encuentran en ejecucion.

- **docker stop (ID del contenedor\nombre):** Detenemos la ejecucion del contenedor con el ID o nombre especificado.

- **docker restart (ID del contenedor\nombre):** Reinicia el contenedor con el ID o nombre especificado.

#### - *Eliminacion de un contenedor:*

- **docker rm (ID del contenedor\nombre):** Elimina el contenedor con el ID o nombre especificado.

 

### **PERSISTENCIA DE DATOS EN UN CONTENEDOR**

- **Volumenes:** Se guardan los datos a pesar de la eliminacion de un contenedor, los datos de un contenedor son efimeros

    - **docker volume create (nombre que le pongo al volumen):** Crea un volumen en docker , hasta este momento no esta asignado a un contenedor en especifico
      
    - **docker run -it -v (nombre del volumen que quiero usar en el contenedor):/(nombre de la carpeta donde quiero que persistan los datos en el contenedor) (ID\nombre de la imagen) bash**: Este comando se usa para usar un volumen para un contenedor desde docker , es decir docker administra los datos mientras el contenedor asignado este en ejecucion.