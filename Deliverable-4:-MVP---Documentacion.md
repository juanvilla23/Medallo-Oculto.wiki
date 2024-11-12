## 1. General Project Introduction

### Discover the Hidden Side of Medellín with "Medallo Oculto"

Tired of finding out about the best cultural and *underground* spots in Medellín by chance? With **Medallo Oculto**, you no longer have to rely on your friends’ *reels* to know what’s happening in the city. This new platform is your direct access to the most authentic events and places in Medellín's cultural scene.

Explore hidden corners, support small local businesses, and connect with artistic communities that are transforming the city. From alternative galleries to urban art fairs, hidden food routes, and *underground* parties, **Medallo Oculto** ensures you’ll never miss out. Everything you need to discover beyond the tourist guides is right here at your fingertips!

In other words, **Medallo Oculto** is a web platform developed with the aim of centralizing information about the most representative events and places in Medellín's cultural and *underground* scene, offering an accessible and organized experience for users.

## 2. Usage Instructions

### 2.1 Prerequisites

#### Required Software

- **Django**: The main framework for web development in "Medallo Oculto." Django, with its high-level architecture, allows for building a robust and scalable system, integrating both business logic and the advanced functionalities necessary to manage users, events, and places in real-time. Its ORM (Object-Relational Mapping) system facilitates interaction with the PostgreSQL database, ensuring data integrity and speed.

- **Leaflet and OpenStreetMap (OSM)**: Integrating Leaflet with OpenStreetMap (OSM) data was essential for offering an interactive map experience in "Medallo Oculto." These tools allow users to precisely locate events and cultural sites in Medellín. OSM provides a detailed, accessible map of the city, while Leaflet facilitates the implementation of interactive and customizable features within the map.

- **Cloudinary**: For image management, Cloudinary is used to store and optimize photos of events, places, and local businesses efficiently. With Cloudinary, images load quickly and adapt to the user's device, improving platform performance and offering a high-quality visual experience.

- **PostgreSQL**: The main database for "Medallo Oculto" is PostgreSQL, ensuring secure and fast storage of all data related to events, users, and locations. PostgreSQL is a relational database that offers excellent capacity to handle large volumes of data and complex queries, guaranteeing platform scalability.

- **Docker**: Docker is implemented to facilitate the creation and deployment of consistent development and production environments. With Docker, "Medallo Oculto" can be deployed quickly and reproducibly by encapsulating all necessary components within containers, simplifying development and deployment across environments.

- **WSL (Windows Subsystem for Linux)**: In project development, WSL allows running a Linux environment directly on Windows machines, making it easier to use Linux-native development tools and simplifying dependency installation and management. This ensures greater compatibility and convenience in the development workflow for those working on Windows.

### Docker

These instructions will help you configure and run the Docker container for this project.

#### Prerequisites

- **Docker** and **Docker Compose** must be installed on your machine. You can download them from [Docker Desktop](https://www.docker.com/products/docker-desktop/) for Windows and Mac, or from your system's repositories on Linux.

### Instructions to Run the Project
#### - Clone the Repository

1. **Open WSL**

2. **Navigate to the Working Directory**: If you want to clone the repository into a specific directory, use the `cd` command to move to that directory. Example:
   ```bash
   cd C:/path/to/directory

3. **Clone the repository**
  git clone https://github.com/juanvilla23/Medallo-Oculto.git

4. Configure the **.env** file. We have a template on how to do this in **.env_template** with the instructions.

5. **Intermediate steps**:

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

9. Finally, the application will be available at http://localhost:8000.

#### Dependencies and How to Install Them

- **Example of dependency installation**: To install the necessary dependencies, use the following commands:
  ```bash
  pip install -r requirements.txt

## 3. Project Structure Explanation

### 3.1 Project Structure  

Explanation of the main folder and file structure.

```
MEDALLO-OCULTO  
├── resources  
├── src  
│ ├── events  
│ ├── MedalloOculto  
│ ├── places  
│ ├── routes  
│ ├── static  
│ ├── tests  
│ ├── users  
│ └── views  
├── .dockerignore  
├── Dockerfile  
├── manage.py  
├── requirements.txt  
├── venv  
│ └── (virtual environment)  
├── .env  
├── .env.template  
├── .gitignore  
├── compose.yaml  
└── README.md  
```

The Medallo Oculto project is organized in a clear and modular structure that facilitates the development, maintenance, and deployment of the application. Below is a description of the main folders and files that make up this project.

#### **Folders and Files Structure**

**Main Folder:** `MEDALLO-OCULTO`  
The root folder of the project contains the files and folders necessary for the configuration, development, and deployment of **Medallo Oculto**.

**Subfolders**

- **resources**: Stores additional resources that may be necessary in the development or documentation of the project, such as images, design files, or reference material.

- **src**: This is the core of the application. Within this folder are all main modules and components structuring the functionality of **Medallo Oculto**.

  - **events**: Contains files and logic related to managing events on the platform, including models, views, and controllers that handle the creation, editing, and display of cultural and *underground* events in Medellín.

  - **MedalloOculto**: This directory contains Django's global application configuration, such as main settings (`settings.py`), URL management (`urls.py`), and other essential configurations for platform functionality.

  - **places**: Houses components managing points of interest within Medellín. This application allows for the storage and display of details for various cultural and *underground* spots in the city.

  - **routes**: Manages routes within the application. This module includes the logic necessary for calculating, displaying, and optimizing routes to events and places, integrating maps and relevant information for users.

  - **static**: Stores static files such as CSS, JavaScript, and other static resources necessary for design and user interface interaction.

  - **tests**: Contains unit and integration test files for the application. Here, various modules are tested to ensure proper functioning and to prevent errors.

  - **users**: Manages logic related to user authentication, registration, and profile management, including personalization for each account on the platform.

  - **views**: Includes templates and views, serving as intermediaries between business logic and visual representation. Here, interfaces are built for users to see and interact with.

#### **Configuration Files and Tools**

- **.dockerignore**: Specifies files and folders to exclude when building the Docker image for the application, optimizing image size and deployment efficiency.

- **Dockerfile**: Defines steps necessary to build a Docker image for **Medallo Oculto**, including dependency configuration, environment variables, and start commands to run the application in a container.

- **manage.py**: The main Django command file, allowing for administrative tasks such as database migrations, test execution, and launching the development server.

- **requirements.txt**: List of necessary dependencies for the application, specifying the packages and versions to install for proper application functionality.

- **venv**: Contains the project's virtual environment, where dependencies are installed to isolate them from the operating system and avoid conflicts with other projects.

  - `(virtual environment)`: Directory containing libraries and dependencies necessary for the project. This allows for a reproducible development environment across different machines.

- **.env**: Environment variable file storing sensitive information such as API keys, database credentials, and environment-specific configurations.

- **.env.template**: Template for the `.env` file, guiding developers in configuring their local environment variables.

- **.gitignore**: List of files and folders to exclude from Git version control, such as local configuration files, dependencies, and the virtual environment.

- **compose.yaml**: Docker Compose configuration file that defines and configures services necessary for the application, facilitating the deployment and execution of multiple containers together.

- **README.md**: Document providing an introduction to the project, installation instructions, configuration, and deployment for **Medallo Oculto**. It is the first reference point for understanding and working with the project.

This modular and well-organized structure ensures that **Medallo Oculto** is a scalable and easy-to-maintain application, enabling efficient collaboration and quick implementation in any environment.

## 4. User Journey

Flow guide for the end user in the application, describing the different parts and how to navigate through them.

1. **Home Page**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Vista%20Inicial.jpg) 

   With the buttons at the top, we can access the rest of the functionalities. For example, to take a complete tour, let’s assume we click on the "My Profile" button; then, we would have the following views:

2. **My Profile (Promotor view)**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Profile_Promotor.jpg)

   **My Profile (Turist view)**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Profile_Turist.jpg)

   Here we find the user’s basic information, along with a sidebar navigation menu that allows us to access a few new views. To continue the tour, let's suppose we click on "Places of Interest."

3. **Places of Interest**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/CRUD_InteretPlaces.jpg)

   Here we can see the names, descriptions, and addresses of all the created places in an organized way, along with access to "View," "Create," "Edit," and "Delete" each one. Deleting an item will remove it from the list, while editing or creating will bring us to this view:

4. **Create/Edit Place of Interest**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Edit_InteretPlaces.jpg)

   Similarly, we find Events.

5. **Create/Edit Events**: ![](#)

   However, for the correct creation of a route, we require three connected views.

6. **Create Route**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Create_route.jpg)

   Then, we add places to the route.

7. **Add Routes**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/places_selection_createroute.jpg)

   And if needed, edit them.

8. **Edit Routes**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Edit_route.jpg)

### Additional Views

1. **Log In View**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Log_In.jpg)
2. **Sign In View**: ![](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Sign_In.jpg)


