# Tables:
* Users 
* Sessions
* Groups
* Meetings
* MealProviders
* Meals
* Places

> By default all column names are using CamelCase

***

## "Users" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| Email     |       | Unique |
| FirstName |       |        |
| LastName  |       |        |
| PassHash  |       |        |
| IsAdmin   |       |        |
|           |       |        |



***

## "Sessions" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| UserId    | FK    |        |
| Token     |       |        |
| StartDate |       |        |
| DueDate   |       |        |

***

## "Groups" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| CreatorId | FK    |        |
| Note      |       |        |
| Avatar    |       | BLOB   |


***
## "Meetings" table structure
| Column     | PK/FK | Note   |
| ---------- | ----- | ------ |
| Id         | PK    |        |
| DateTime   |       |        |
| Name       |       |        |
| GroupId    | FK    |        |
| CreatedById|       |        |

***
## "MealProviders" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| Name      | FK    |        |
| Note      |       |        |
| Address   |       |        |
| Site      |       |        |

***
## "Meals" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| Name      |       |        |
| ProviderId| FK    |        |
| Image     |       | BLOB   |
|           |       |        |


***
## "Places" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| Name      |       |        |
| Address   |       |        |
| Site      |       |        |
|           |       |        |


***
## "MealsInMeetings" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| MealId    | FK    |        |
| MeetingId | FK    |        |
| VotesNum  |       |        |

***
## "PlacesInMeetings" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| PlaceId   | FK    |        |
| MeetingId | FK    |        |
| VotesNum  |       |        |

***
## "UsersInGroups" table structure
| Column    | PK/FK | Note   |
| --------- | ----- | ------ |
| Id        | PK    |        |
| UserId    | FK    |        |
| GroupId   | FK    |        |
| IsAdmin   |       |        |

