# Tables:
* Users 
* Sessions
* Groups
* Meetings
* MealProviders
* Meals
* Places

***

## "Users" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| ID        | PK    |        |
| Email     |       | Unique |
| FirstName |       |        |
| LastName  |       |        |
| passHash  |       |        |
| isAdmin   |       |        |
|           |       |        |



***

## "Sessions" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| ID        | PK    |        |
| userId    | FK    |        |
| token     |       |        |
| startDate |       |        |

***

## "Groups" table structure

***
## "Meetings" table structure

***
## "MealProviders" table structure

***
## "Meals" table structure

***
## "Places" table structure

