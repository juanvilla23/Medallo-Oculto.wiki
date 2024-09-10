# Solution Description:

After developing two proof-of-concept projects, we decided to use **Leaflet** because it offers far more customization options than other libraries, including plugins like **EasyButton**, which we implemented in the main view’s code. We created a **Django project** with two apps: **routes** and **places**.

![image](https://github.com/julianvb03/MedalloOculto_PC/blob/main/resources/images/Functionality-1.png?raw=true)

### Routes Application:
This is the main application in the project, where we created an interactive map with various options for the user, such as searching for routes and places, previewing places, creating and visualizing routes, among other features.

### Places Application:
This app handles the logic for creating points of interest, as well as the form for adding new places. We render a view that displays all places in the application, providing more information than the routes app.

We use **JavaScript** with **Leaflet** to manage the map. One of the key advantages of this setup is the ability to scale the application by using plugins like **MarkerCluster** to improve performance as the number of markers grows. However, at the moment, managing up to 1,000 markers works efficiently for the application.

## External Dependencies:
We use a **Postgres** database running in a Docker container, as it provides a reliable way to normalize the data while the team develops the project. Additionally, we use a **C++ API** to power an efficient routing engine, with two instances: one for vehicle routes and another for pedestrian routes.

---
## Deployment diagram
![image](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Diagrama_despliegue.jpg)

## Components diagram
![image](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Components_Diagram.png)

---

# Deeper Detailed Technical Description of the Medallo Oculto Project

## 1. Project Structure
The structure of the Medallo Oculto project is organized into several folders and files that support both the backend and frontend. Below is a description of the main technical structure of the project:

```
├── README.md
├── compose.yaml
├── resources
│   ├── data
│   │   ├── car_profile (OSRM files for vehicle routes)
│   │   └── foot_profile (OSRM files for pedestrian routes)
│   ├── images (diagrams and product visions)
│   └── scripts (SQL scripts for data insertion)
├── src
│   ├── Dockerfile (Docker container definition)
│   ├── MedalloOculto (main configuration of the Django project)
│   ├── places (logic and views related to points of interest)
│   ├── routes (logic and views related to tourist routes)
│   ├── requirements.txt (project dependencies)
│   └── tests (project test suite)

```

## 2. Project Technical Architecture
### **Frontend**
The frontend uses a user-friendly and responsive web interface based on **HTML**, **CSS**, and **JavaScript**. The interactive map is managed with **Leaflet**, which allows users to visualize points of interest and routes, with dynamic interaction through plugins such as **EasyButton** and **MarkerCluster**.

### **Backend**
The backend is developed using **Django**, a robust web framework that handles application logic, data persistence, and integration with external APIs. The application is divided into modules like `places` and `routes`, facilitating the management of tourist routes and points of interest.

### **Database**
A **PostgreSQL** database, hosted in a **Docker** container, is used to store information about users, places, routes, and events. This setup ensures scalability and reliability in data management.

### **External Services**
The routing system is based on integration with **OSRM (Open Source Routing Machine)**, providing advanced routing functionality for both vehicles and pedestrians. Additionally, **OpenStreetMap** data is used for geolocation.

## 3. Key Functionalities
- **Interactive Map:** Users can visualize points of interest, filter by category, and create personalized routes.
- **Rating and Comment System:** Users can rate and comment on places and routes.
- **Publishing New Places:** Users can add new places with descriptions and photos.
- **Event Calendar:** Event promoters can publish events, and users can search for local activities.
- **Event Analytics:** Event promoters can access detailed analytics of user interactions with their events.

## 4. External Dependencies
- **Leaflet.js** for map visualization.
- **PostgreSQL** for database management.
- **OSRM** for vehicle and pedestrian routing.
- **Docker** for deployment and management of backend services and the database.

This is a detailed summary of the Medallo Oculto project, highlighting its technical structure and key functionalities.