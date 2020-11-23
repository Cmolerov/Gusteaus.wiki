## Users
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| firstName      | string      | not null   |
| lastName       | string      | not null   |
| email          | string      | not null, unique   |
| password       | string      | not null   |
| hashedPassword | string      | not null |
| role           | string      | not null   |



## Restaurants
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| Name           | string      | not null   |
| location       | string      | not null   |
| cuisine        | string      | not null   |
| takeOut        | boolean     | not null   |
| restaurantImage        | string     | not null   |

## Resveration
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| userId         | text        | not null, fk User.id |
| dateTime       | integer     | not null |
| restaurantId   | integer     | not null, fk restaurant.id  |


## Reviews
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| content        | text        |  char limit 1000 |
| userId         | integer     | not null, fk User.id  |
| restaurantId   | integer     | not null, fk restaurant.id  |


## favorites
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| userId         | text        | not null, fk User.id |
| restaurantId   | integer     | not null, fk restaurant.id  |


