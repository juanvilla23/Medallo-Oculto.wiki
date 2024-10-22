## 1. UX
The team recognizes the importance of user experience. Therefore, we have been working on style standards to make the application more cohesive and visually appealing. We have dedicated time to developing tools that will help us achieve this goal.

> [!IMPORTANT]
> The new style has not yet been fully implemented in the application, so it will be one of our key focuses in future sprints.

1. Color Palette:
<p align="center">
  <img src="https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Paleta%20de%20colores.png" width="700" height="500">
</p>

2. Application Mockups [LINK](https://www.figma.com/design/1y7XrmvU1jfnvD27YMwJsP/Mock_ups_p1_medallo_oculto?node-id=0-1&node-type=canvas):
<p align="center">
  <img src="https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Mockups.png" width="700" height="500">
</p>

## 2. Project Status
We have focused on authentication, which we previously defined in past sprints to be implemented via Google authentication. Additionally, we have been working on views that allow users to explore routes and points of interest more intuitively, enabling them to create, edit, and delete these entities.

<table align="center">
  <tr>
    <td>
      <img src="https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Ruta-Tabla.png" alt="Image 1" style="width: 400px;">
    </td>
    <td>
      <img src="https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/Lugares-Tabla.png" alt="Image 2" style="width: 400px;">
    </td>
  </tr>
</table>

## 3. Application Data
With the features currently implemented, our data model and data dictionary are as follows:
<p align="center">
  <img src="https://github.com/juanvilla23/Medallo-Oculto/blob/main/resources/images/DataBase-Status.png" width="700" height="500">
</p>

### Table: `interest_place`

| Field        | Type             | Description                                                       |
|--------------|------------------|-------------------------------------------------------------------|
| `id`         | bigint            | Unique identifier for the place of interest.                      |
| `name`       | varchar(200)      | Name of the place of interest.                                    |
| `description`| text              | Description of the place of interest.                             |
| `categories` | varchar(100)[]    | List of categories associated with the place of interest.         |
| `status`     | boolean           | Status of the place (active/inactive).                            |
| `latitude`   | numeric(9,6)      | Geographic latitude of the place of interest.                     |
| `longitude`  | numeric(9,6)      | Geographic longitude of the place of interest.                    |
| `images`     | varchar(600)[]    | List of images associated with the place of interest.             |

### Table: `route`

| Field   | Type         | Description                                  |
|---------|--------------|----------------------------------------------|
| `id`    | bigint        | Unique identifier for the route.             |
| `name`  | varchar(200)  | Name of the route.                           |

### Table: `route_interest_place`

| Field             | Type                        | Description                                                                 |
|-------------------|-----------------------------|-----------------------------------------------------------------------------|
| `id`              | bigint                      | Unique identifier for the relationship between a route and a place of interest. |
| `created_at`      | timestamp with time zone    | Date and time when the relationship was created.                            |
| `updated_at`      | timestamp with time zone    | Date and time of the last update to the relationship.                       |
| `interest_place_id`| bigint                      | Identifier for the place of interest (relation to `interest_place`).        |
| `route_id`        | bigint                      | Identifier for the route (relation to `route`).                             |

### Table: `categories`

| Field   | Type         | Description                         |
|---------|--------------|-------------------------------------|
| `id`    | integer       | Unique identifier for the category. |
| `name`  | varchar       | Name of the category.               |

### Table: `place_categories`

| Field         | Type         | Description                                             |
|---------------|--------------|---------------------------------------------------------|
| `place_id`    | integer      | Identifier for the place of interest (relation to `interest_place`). |
| `category_id` | integer      | Identifier for the category (relation to `categories`).  |

---

### Relationships between tables:
1. **`interest_place` and `route_interest_place`**: A place of interest (`interest_place`) can be related to multiple routes (`route`) through the intermediary table `route_interest_place`.
2. **`route` and `route_interest_place`**: A route can have multiple associated places of interest through the `route_interest_place` table.
3. **`interest_place` and `place_categories`**: A place of interest can have several categories associated with it through the `place_categories` table.
4. **`categories` and `place_categories`**: Each category can be associated with multiple places of interest via the `place_categories` table.

## 4. Future Development Focus
In upcoming iterations, we will focus on ensuring visual consistency and properly integrating the features we’ve already implemented. This includes extending the authentication system throughout the entire application, as we are nearing a successful Minimum Viable Product.



