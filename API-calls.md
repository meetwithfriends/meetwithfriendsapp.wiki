#Endpoint list
> All calls except **signin** and **signup** should contain "token" parameter in header. 
> "token" value received in **signin** call response
### Sign-in
#### **POST** Sign in metod call example: 
>POST [YOUR_SERVER_ADDRESS/signin]
```JSON
Request:
{
    "name": "AwesomeUser",
    "pass": "AwesomePass"
}
Response: 200 OK
{
    "name": "AwesomeUser",
    "token": "F2D052C796A264A666EE76B5350EB7BE"
}
```
### Sign-Up
#### **POST** Sign up metod call example:
>POST [YOUR_SERVER_ADDRESS/signup]
```JSON
Request:
{
    "name": "AwesomeUser",
    "pass": "AwesomePass"
}
Response: 200 OK
{
}
```
### Create friends group
### Add user to group
### Get event_places
### Add event_place
### Get meal_vendors
### Add meal_vendor
### Get meals
### Add meal
### Set Event
- ? VOTING SYSTEM?
- Meal
- Place
- Time
