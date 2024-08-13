# Descripcion of the problem:
In the city of Medellín tourism has grown exponentially in recent years; the information that the tourists receive about some touristic places is fake and this information is desorganized. The problem not only affects a those who visit Medellín, it also affects tour guides or people who organize cultural events because some places or events are not so popular and many don´t know about those, sometimes people want to know new places of the city but they don´t know where to go or what plan to make.

# Purpose:
The purpose of Medallo Oculto is to provide tourists visiting Medellín with organized, reliable, and dynamically presented information about the city's tourist attractions, while also highlighting those lesser-known places. In this way, we will help tourists discover and enjoy the diverse cultural and recreational offerings of the city, facilitating tourism in Medellín not only for foreigners but also for locals. Additionally, everyone will have the opportunity to contribute to the construction of a map of places waiting to be discovere.
## Objective
The objective of Medallo Oculto is to facilitate tourism in Medellín, both for foreigners and locals, by providing a digital platform that organizes and presents reliable and detailed information about the city's tourist attractions. Additionally, Medallo Oculto aims to promote and give visibility to those lesser-known spots, creating a richer and more diverse experience for visitors.
## Scope

### 1. Target Audience:

- **Foreign Tourists:** People visiting Medellín for the first time, looking to explore both popular tourist sites and lesser-known spots.
- **Local Tourists:** Residents of Medellín and surrounding areas who are interested in discovering new places in their own city, from historical sites to hidden gems.
- **Event Promoters:** Organizers of cultural, recreational, and tourist events who want to showcase their activities to a broad and diverse audience.

### 2. Platform Functionalities:

- **Interactive Map:**
  - Develop an interactive map that allows the visualization of points of interest with filtering options by categories and distance.

- **Rating and Comment System:**
  - Implement a system that allows users to rate and comment on places and routes, providing useful feedback to other users.

- **Publishing New Places:**
  - Provide a mechanism for users to add new places to the map, including descriptions, photos, and other relevant details.

- **Route Creation and Tracking:**
  - Develop functionality for users to create and share personalized routes, allowing others to follow and rate them.

- **Event Calendar:**
  - Include a dedicated section for event promotion, where organizers can post activities, and users can search for events by date and type.
- **Data Analytics for Event Promoters:**
   - Provide event promoters with a data analytics tool that allows them to obtain detailed information about user interaction with their events. This will 
   include data on who plans to attend, the ratings received, and participant comments, helping them better understand the impact and reception of their 
   events.
## 3. Technical Development:

- **Frontend:** Development of a user-friendly and responsive web interface using modern technologies such as HTML, CSS, and JavaScript.
- **Backend:** Implementation of a robust backend using technologies like Django, handling application logic, database management, and integration with external APIs for mapping and routing services.
- **Database:** Configuration of a scalable database to store information about users, places, routes, and events. Consider using PostgreSQL.
- **External APIs:** Integration with services such as  OpenStreetMap, or OSRM to provide mapping, routing, and geolocation functionalities.




# Domain model
We define the domain of the problem as:

![image](https://github.com/user-attachments/assets/9b7716e9-11fc-4fb4-93c9-8c50833d5f06)

# Product Vision
Is a product for **tourists** and **event promoters** in Medellín who have to *find clear and organized information about tourist spots and events in the city and by the promoters to have opportunity to promote their events. It is called **Medallo Oculto** and is a **web application** that provides a comprehensive city map with markers for points of interest and events, especially lesser-known places and besides it allows the promoters to share their events. Unlike **Google Maps or enMedallo**, our web application will be more dynamic, as it not only provides information about places but also creates routes that tourist can follow to explore the city in a unique and enriching way.

![image](https://github.com/user-attachments/assets/eb4a8964-dadc-43f8-8ce1-d6415f0347ea)

# High Level Diagram 

![Not found](https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/HL_Diagram.png)

---

# Moscow
## Full requirements list
In the following link are weightings of each functional requirement: [LINK](https://eafit-my.sharepoint.com/:x:/r/personal/jcvillac_eafit_edu_co/_layouts/15/Doc.aspx?sourcedoc=%7BA8009C02-49A8-48BE-8DFD-B7230F7CCFAF%7D&file=PlantillaRequisitos.xlsx&action=default&mobileredirect=true&wdOrigin=OFFICE-OFFICE-METAOS.FILEBROWSER.FILES-FOLDER) 



| Code | Requirement | Acceptance Criteria | Weight |
|:----:|:-----------:|:-------------------:|:------:|
| RF01 Create Event | **As a promoter**, **I want** to be able to fill out a form that allows me to move my event to the approval phase **so that** people can later interact with it on the page. |The status in which an event request is before being approved. The promoter will be able to send the form only when all the information is complete: event name, description, image, price, date and time, category, capacity, and address. | SHOULD |
| RF02 Create Place | **As a User**, I want to be able to fill out a form that allows me to share a new place **so that** other people can visit these places | The tourist will be able to send the form only when all the information is complete:  name place, description, image, category, and address. | COULD |
| RF03 Create Touristic Routes | **As a user**, I want to be able to select different places to create my own routes **so that** other people can see these routes. |The system will display a list of pre-created places for the user to select from. The user to be able to search places to add to route.  When the user selects all the places, they will be able to share their routes. | MUST |
| RF04 Delete Events | **As an administrator**, I want to have the possibility to delete events **so that** the application remains update besides some event was canceled unexpectedly | When the administrator wants to delete a event, the system will send a confirmation message to confirm the deletion of the event. | SHOULD |
| RF05 Delete Place| As an User, I want to have the possibility to delete places **so that** the application remains updated | When the user wants to delete a place, the system will send a confirmation message to confirm the deletion of the place. |COULD |
| RF06 Delete Routes | **As an User**, I want to have the possibility to delete routes **so that** the application remains updated | - When the user wants to delete a route, the system will send a confirmation message of confirm the deletion of the route. | COULD |
| RF07 Delete User| **As an administrator**, I want to have the possibility to delete users **so that** there is control over users who exhibit a bad   behavior | When the administrator wants to delete a user, the system will send a confirmation message of confirm the deletion of the user. | COULD |
| RF08 Update Event | **As a promoter**, I want the ability to change the information of my event in the case occur an unexpected event occurs **so that** the users are update with the information. | The promoter   will be able only to change the date and time, address and capacity.  When an event is updated, it will be reviewed again for approval. | MUST |
| RF09 Update Place | **As a User**, I want the ability to change the information of a place in the case the place change of address **so that** the users are update with the information. | The user   will be able only to change name, image and address. When an event is updated, it will be reviewed again for approval. | SHOULD |
| RF010 Update Route | **As a User**, I want the ability to change the information of a route in the case some places change   **so that** the users are update with the information. | The user will be able only to change places. | MUST |
| RF011 Visualize Place | **As a tourist**, I want to have a personal space within the application where I can view places **so that** the tourists can easily find places of interest. | When the tourist logs into the application they must be able to access to a map with places of interest where each place will be represented for a color point.  When the tourist select a interest point the system will show them a description, photo and qualification about place in a market | MUST |
| RF012 Visualize Map | **As a tourist**, i would like to be able to visualize on a map the tourist spots or where there is an event to know which one to choose to visit.  | When the tourist is in the application, the system will allow them to visualize a map with a different colored points that will be classified by categories of activities. When the tourist selects an interest point the system will show them a description, photo and qualification about place in a market | MUST |
| RF013 Visualize Event Analytics | **As a promoter**, I want to be able to see how many people have interacted with my events, the rating users have given them, and the number of times they were interact with the event **so that** the promoters be able to analyze this information and make decisions. | When the promoter is in the application, the system will allow them to visualize each event created. When the promoter selects an event, the system will show the average rating users have given them, and the number of times they were interact with the event. | SHOULD |
| RF014 Rate Places | **As a tourist**, I would like to be able to rate places **so that** there is an overall opinion in the community and each place has a rating, creating feedback to these events | **1.** The system will allow to user to rate each place visited. **2.** The qualification of each place will be with a rating of 1 to 5 stars.¿The qualification of each place will be updating each that a user realizes his qualification. The qualification of each place will be a average of all the qualifications of each user | MUST |
| RF015 Rate Events | **As a tourist**, I would like to be able to rate events **so that** there is an overall opinion in the community and each event has a rating, creating feedback to these events. | **1.** The system will allow to user to rate each event.The qualification of each event will be with a rating of 1 to 5 stars. The qualification of each event will be updating each that a user realizes his qualification. The qualification of each event will be an average of all the qualifications of each user | MUST |
| RF016 Rate Routes | **As a tourist**, I would like to be able to rate routes **so that** there is an overall opinion in the community and each route has a rating, creating feedback to these routes. |  The system will allow to user to rate each route. The qualification of each route will be with a rating of 1 to 5 star. The qualification of each route will be updating each that a user realizes his qualification.  The qualification of each route will be a avenge of all the qualifications of each user. | SHOULD |
| RF017 Approve Events | **As a administrator** I want the ability to review each event that the promoters propuse **so that** there is control over events and into the application there is not events without sense.  | When the administrator is in the application, he will be able to visualize the event request.When the administrator selects an event will be able to visualize the form filled for the promotor and will be to able accepts or decline the request.When the administrator accepts the request, the event will be exhibited in the application. | MUST |
| RF018 Approve Places | **As a administrator** I want the ability to review each new place **so that** there is control over places and into the application there is not places without sense. | When the administrator is in the application, he will be able to visualize the places request. When the administrator selects a place will be able to visualize the form filled for the tourist and will be to able accepts or decline the request. When the administrator accepts the request, the place will be exhibited in the application. | SHOULD |
| RF019 Place Search Tab | **As a user**, I want the ability to search for places, routes, and events using a search bar **so that** tourists can easily find specific references or create custom routes. This functionality will enhance the user experience by providing comprehensive and flexible search options. | The search bar must allow searching for places, routes, and events, providing relevant and accurate results. **2.** The search bar must be visible and accessible on the main application interface, with results presented clearly and organized. Users must be able to select multiple places and events to create a customized route, with automatic suggestions based on user selections.  The search bar must be easy to use, with autocomplete and spell correction, and with fast response times for a seamless experience. | SHOULD |
| RF020 Filter Place | **As a tourist**, I would like to be able to filter places on a map **so that** I can view in detail the locations that interest me the most by category.| The system will allow the user to filter places on the map by different categories (culture,dance,sport,nature). The filtered results will be visually represented on the map, highlighting only the selected categories.The user can select one or multiple categories at a time to narrow down the locations displayed. The map will update in real-time as the user selects or deselects categorie | SHOULD |

# Explaining the prioritization technique:
### MoSCoW Prioritization

The **MoSCoW** method is a popular technique used to prioritize requirements in a project by categorizing them into four different levels of importance:

1. **Must Have (M):**  
   These are the requirements that are absolutely essential for the project. Without them, the project will not be considered successful or functional. They represent the minimum usable subset of the requirements and are critical to the system’s operation.

2. **Should Have (S):**  
   These are important requirements, but they are not critical. The project can still be delivered without them, but their absence might create issues, reduce the efficiency, or make the system less optimal. These should be included if possible, within the available resources.

3. **Could Have (C):**  
   These are desirable but not necessary. They represent "nice-to-have" features that can be included if time and resources permit. They often provide added value or enhanced user experience, but their omission does not affect the overall functionality.

4. **Won’t Have (W):**  
   These are the least critical requirements that will not be implemented in the current project or release. They might be deferred to a future phase or release. This category helps to clarify what is explicitly out of scope, preventing scope creep.

### Urgency

**Urgency** refers to the time sensitivity of the requirement. It assesses how soon the requirement needs to be implemented. High urgency implies that the requirement must be addressed immediately, often due to deadlines, legal requirements, or to prevent potential risks. Low urgency means that the requirement can be postponed without significant consequences.

### Business Value

**Business Value** assesses the impact that fulfilling the requirement will have on the business. High business value indicates that the requirement will significantly contribute to the business's goals, such as increasing revenue, reducing costs, improving customer satisfaction, or gaining a competitive advantage. Low business value means the requirement has a lesser impact on achieving strategic objectives.

### Why We Chose These Criteria?

- **MoSCoW** provides a structured way to classify requirements based on their necessity. This helps ensure that critical needs are met first, without overwhelming the team with less important tasks.

- **Urgency** allows the team to focus on the most time-sensitive requirements, ensuring that deadlines are met and that no critical elements are delayed.

- **Business Value** ensures that the team's efforts are aligned with the strategic goals of the organization, prioritizing work that will provide the most benefit to the business.



