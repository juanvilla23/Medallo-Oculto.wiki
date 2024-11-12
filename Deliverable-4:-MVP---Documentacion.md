## 1. Introduccion General del Proyecto
### Descubre el Lado Secreto de Medellín con "Medallo Oculto"

¿Estás cansado de enterarte por casualidad de los mejores parches culturales y *underground* de Medellín? Con **Medallo Oculto**, ya no tienes que depender de los *reels* de tus amigos para saber qué está pasando en la ciudad. Esta nueva plataforma es tu acceso directo a los eventos y lugares más auténticos de la escena cultural de Medellín.

Explora rincones desconocidos, apoya a pequeños negocios locales y conecta con comunidades artísticas que están transformando la ciudad. Desde galerías alternativas hasta ferias de arte urbano, rutas gastronómicas escondidas y fiestas *underground*, **Medallo Oculto** te asegura que nunca te quedarás sin plan. Todo lo que necesitas para descubrir lo que no ves en las guías turísticas está aquí, ¡al alcance de tu mano!

Es decir, **Medallo Oculto** es una plataforma web desarrollada con el objetivo de centralizar la información sobre los eventos y lugares más representativos de la escena cultural y *underground* de Medellín, ofreciendo una experiencia accesible y organizada para los usuarios.

## 2. Instrucciones de Uso

### 2.1 Requisitos Previos

#### Software requerido

- **Django**: El marco principal para el desarrollo web de "Medallo Oculto". Django, con su arquitectura de alto nivel, permite construir un sistema robusto y escalable, integrando tanto la lógica de negocio como las funcionalidades avanzadas necesarias para manejar usuarios, eventos y lugares en tiempo real. Su sistema ORM (Object-Relational Mapping) facilita la interacción con la base de datos PostgreSQL, asegurando la integridad y rapidez de los datos.

- **Leaflet y OpenStreetMap (OSM)**: La integración de Leaflet junto con los datos de OpenStreetMap (OSM) fue clave para ofrecer una experiencia interactiva de mapas en "Medallo Oculto". Estas herramientas permiten a los usuarios localizar con precisión eventos y lugares culturales en Medellín. OSM proporciona un mapa detallado y accesible de la ciudad, mientras que Leaflet facilita la implementación de funciones interactivas y personalizables dentro del mapa.

- **Cloudinary**: Para la gestión de imágenes, se utiliza Cloudinary, que permite almacenar y optimizar las fotografías de eventos, lugares y comercios locales de forma eficiente. Con Cloudinary, las imágenes se cargan de manera rápida y se adaptan al dispositivo del usuario, mejorando el rendimiento de la plataforma y ofreciendo una experiencia visual de alta calidad.

- **PostgreSQL**: La base de datos principal de "Medallo Oculto" es PostgreSQL, que asegura un almacenamiento seguro y rápido de todos los datos relacionados con eventos, usuarios y ubicaciones. PostgreSQL es una base de datos relacional que ofrece una excelente capacidad para manejar grandes volúmenes de datos y consultas complejas, garantizando la escalabilidad de la plataforma.

- **Docker**: Docker se implementa para facilitar la creación y despliegue de entornos de desarrollo y producción consistentes. Con Docker, "Medallo Oculto" puede ser desplegado de manera rápida y reproducible, ya que encapsula todos los componentes necesarios dentro de contenedores, simplificando tanto el desarrollo como la implementación en otros entornos.

- **WSL (Windows Subsystem for Linux)**: En el desarrollo del proyecto, WSL permite ejecutar un entorno Linux directamente en máquinas Windows, facilitando el uso de herramientas de desarrollo propias de Linux y simplificando la instalación y gestión de dependencias. Esto asegura una mayor compatibilidad y comodidad en el flujo de trabajo de desarrollo para aquellos trabajando en Windows.

### Docker

Estas instrucciones te ayudarán a configurar y ejecutar el contenedor Docker para este proyecto.

#### Prerrequisitos

- **Docker** y **Docker Compose** deben estar instalados en tu máquina. Puedes descargarlos desde [Docker Desktop](https://www.docker.com/products/docker-desktop/) para Windows y Mac, o desde los repositorios de tu sistema en Linux.

### Instrucciones para Ejecutar el Proyecto
#### - Clonar el Repositorio

1. **Abre WSL**

2. **Navega al Directorio de Trabajo**: Si deseas clonar el repositorio en un directorio específico, usa el comando `cd` para moverte a ese directorio. Ejemplo:
   cd C:/ruta/del/directorio

3. **Clonar el repositorio**
  git clone https://github.com/juanvilla23/Medallo-Oculto.git

4. Configure the **.env** file. We have a template on how to do this in **.env_template** with the instructions.

5. **Pasos intermedios**:

### Executing SQL Scripts

In the **/resources/scripts** directory, there are several scripts that create routes and points of interest. These scripts are used during development for testing purposes and to ensure that all developers work with the same data. You can run these scripts by entering the Docker container with the following command:

```bash
docker exec -it MO-postgres bash
```

Once inside the container, you can execute the selected script with the following command:

```bash
psql -U [USER] -d [DATABASE_NAME] -f /data/[SQL_SCRIPT]
```


### Router Machines Configuration

In the `resources/data` directory, you can find two subdirectories where you need to configure the necessary data for routing in the application. We use [OSRM](https://project-osrm.org/), and each subdirectory, **car_profile** and **foot_profile**, represents the two travel modes in the application. Each one has instructions for processing the data for the specified profile. We use an instance of the **osrm/osrm-backend** Docker image to run the corresponding profile. Below, you can see a generic instruction. You can find more information about **osrm/osrm-backend** on [DockerHub](https://hub.docker.com/r/osrm/osrm-backend).

1. You need to download the data. We use data from [Geofabrik](https://download.geofabrik.de/), specifically data about Colombia, which is our reference point. Example: `wget https://download.geofabrik.de/south-america/colombia-latest.osm.pbf`.

2. The next step is to preprocess the data with the selected profile. Example: `docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-extract -p /opt/car.lua /data/colombia-latest.osm.pbf`. You need to run this command in the directory where the file with the `osm.pbf` extension is located. In the **/opt/car.lua** part, **car** is the selected profile, but you can change this to select another profile, for example, **foot** for pedestrian routes.

3. We need to continue with the preprocessing using the commands `docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-partition /data/colombia-latest.osrm` and `docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-customize /data/colombia-latest.osrm`. If you complete this step, you will have the necessary data to run the `docker-compose` file.

6. Once you have the Docker daemon running and bring up the `docker-compose` with `docker compose up -d`.

7. Make the respective project django migrations with `python manage.py migrate && python manage.py makemigrations`.

8.  you can run the Django application with `python manage.py runserver` 

9. Finally, la aplicación estará disponible en http://localhost:8000.

#### Dependencias y cómo instalarlas

- **Ejemplo de instalación de dependencias**: Para instalar las dependencias necesarias, usa los siguientes comandos:
  ```bash
  pip install -r requirements.txt

## 3. Explicación de las Partes del Proyecto
### 3.1 Estructura del Proyecto
Explicación de la estructura de carpetas y archivos principales.

MEDALLO-OCULTO  
├── resources  
├── src  
│   ├── events  
│   ├── MedalloOculto  
│   ├── places  
│   ├── routes  
│   ├── static  
│   ├── tests  
│   ├── users  
│   └── views  
├── .dockerignore  
├── Dockerfile  
├── manage.py  
├── requirements.txt  
├── venv  
│   └── (entorno virtual)  
├── .env  
├── .env.template  
├── .gitignore  
├── compose.yaml  
└── README.md  

El proyecto **Medallo Oculto** está organizado en una estructura clara y modular que facilita el desarrollo, mantenimiento y despliegue de la aplicación. A continuación, se describen cada una de las carpetas y archivos principales que componen este proyecto.

#### Estructura de Carpetas y Archivos

**Carpeta Principal:** `MEDALLO-OCULTO`
La carpeta raíz del proyecto contiene los archivos y carpetas necesarias para la configuración, desarrollo y despliegue de **Medallo Oculto**.

**Subcarpetas**

- **resources**: Esta carpeta se utiliza para almacenar recursos adicionales que pueden ser necesarios en el desarrollo o documentación del proyecto, como imágenes, archivos de diseño o material de referencia.

- **src**: Es el núcleo de la aplicación. Dentro de esta carpeta se encuentran todos los módulos y componentes principales que estructuran la funcionalidad de **Medallo Oculto**.

  - **events**: Contiene los archivos y lógica relacionados con el manejo de los eventos en la plataforma, incluyendo modelos, vistas y controladores que gestionan la creación, edición y visualización de eventos culturales y *underground* en Medellín.

  - **MedalloOculto**: Este directorio contiene la configuración global de la aplicación Django, como las configuraciones principales (`settings.py`), la gestión de URLs (`urls.py`), y otras configuraciones esenciales para el funcionamiento de la plataforma.

  - **places**: Aquí se agrupan los componentes que gestionan los lugares de interés dentro de Medellín. Esta aplicación permite almacenar y mostrar detalles de distintos puntos culturales y *underground* de la ciudad.

  - **routes**: Encargada de la gestión de rutas dentro de la aplicación. Este módulo incluye la lógica necesaria para calcular, mostrar y optimizar las rutas hacia los eventos y lugares, integrando mapas e información relevante para los usuarios.

  - **static**: En esta carpeta se alojan los archivos estáticos, como hojas de estilo (CSS), archivos JavaScript y cualquier otro recurso estático necesario para el diseño y la interacción en la interfaz de usuario.

  - **tests**: Contiene todos los archivos de pruebas unitarias y de integración para la aplicación. Aquí se prueban los diferentes módulos para asegurar su correcto funcionamiento y prevenir errores.

  - **users**: Esta aplicación dentro del proyecto maneja la lógica relacionada con la autenticación, registro, y gestión de los perfiles de usuario, incluyendo la personalización de cada cuenta en la plataforma.

  - **views**: Incluye las plantillas y vistas de la aplicación, sirviendo de intermediario entre la lógica de negocio y la representación visual. Aquí se construyen las interfaces que los usuarios ven y con las que interactúan.

#### Archivos de Configuración y Herramientas

- **.dockerignore**: Especifica los archivos y carpetas que deben excluirse al construir la imagen Docker de la aplicación, optimizando así el tamaño de la imagen y la eficiencia del despliegue.

- **Dockerfile**: Define los pasos necesarios para construir una imagen Docker de **Medallo Oculto**, incluyendo la configuración de dependencias, variables de entorno y el comando de inicio para ejecutar la aplicación en un contenedor.

- **manage.py**: El archivo de comando principal de Django, que permite ejecutar tareas administrativas como migraciones de base de datos, ejecución de pruebas y lanzamiento del servidor de desarrollo.

- **requirements.txt**: Lista de dependencias necesarias para la aplicación. Aquí se especifican los paquetes y versiones que deben instalarse en el entorno para que la aplicación funcione correctamente.

- **venv**: Contiene el entorno virtual del proyecto, donde se instalan las dependencias para aislarlas del sistema operativo y evitar conflictos con otros proyectos.

  - `(entorno virtual)`: Carpeta donde se ubican las librerías y dependencias necesarias para el proyecto. Esto permite reproducir el ambiente de desarrollo de manera consistente en diferentes máquinas.

- **.env**: Archivo de variables de entorno que almacena información sensible, como claves de API, credenciales de base de datos, y configuraciones específicas del entorno.

- **.env.template**: Plantilla del archivo `.env`, utilizada para guiar a los desarrolladores en la configuración de sus variables de entorno locales.

- **.gitignore**: Lista de archivos y carpetas que deben ser excluidos del control de versiones de Git, como archivos de configuración locales, dependencias y el entorno virtual.

- **compose.yaml**: Archivo de configuración para Docker Compose que define y configura los servicios necesarios para la aplicación, facilitando el despliegue y la ejecución de múltiples contenedores en conjunto.

- **README.md**: Documento que proporciona una introducción al proyecto, instrucciones de instalación, configuración, y despliegue de **Medallo Oculto**. Es el primer punto de referencia para entender y trabajar con el proyecto.

Esta estructura modular y bien organizada garantiza que **Medallo Oculto** sea una aplicación escalable y fácil de mantener, permitiendo una colaboración eficiente y una rápida implementación en cualquier entorno.


## 4. Ruta para el Usuario

Guía de flujo para el usuario final en la aplicación, describiendo las distintas partes y cómo navegar a través de ellas.

1. **Pagina Principal**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Vista%20Inicial.jpg) 
   
Con los botones que se encuentran en la parte superior accederemos al resto de las funcionabilidades, por ejemplo, para dar un recorrido completo, supongamos que damos click en el botón "Mi Perfil", entonces, tendríamos la siguiente vista:

2. **Mi Perfil**: ![](#)

Aqui encontraremos Informacion básica del usuario y podremos ver una barra de navegación lateral que nos permitirá desplazarnos a unas cuantas nuevas vistas, para continuar con el recorrido supongamos que damos click a "Lugares de Interés"

3. **Lugares de Interés**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/CRUD_InteretPlaces.jpg)

Alli podriamos ver los nombres, descripciones y direcciones de todos los lugares creados de un modo comodo, ademas de tener acceso a poder "ver", "Crear", "Editar" y "Eliminar" cada uno de estos, al eliminar el objeto este desaparece del listado, pero al editar o crear tendriamos esta vista:

4. **Crear/Editar Lugar de interés**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Edit_InteretPlaces.jpg)

De manera similar encontraremos Eventos 

5. **Crear/Editar Eventos**: ![](#)

Sin embargo para la correcta creacion de una ruta requerimos de tres vistas conectadas

6.**Crear Ruta**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Create_route.jpg)

para luego añadirle los lugares a la ruta

7. **Añadir Rutas**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/places_selection_createroute.jpg)

y en caso de necesitarlo, editarlos

8. **Editar Rutas**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Edit_route.jpg)


### Vistas adicionales

1. **Vista de Log In**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Log_In.jpg)
1. **Vista de Sign In**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Sign_In.jpg)

