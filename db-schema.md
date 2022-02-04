[dbdiagram layout](https://dbdiagram.io/d/61fd7fc485022f4ee53f4062)

```
Table Users {
  id int [pk, increment]
  username varchar
  email varchar
  hashedPassword varchar
  created_at timestamp
  updatedAt timestamp
}

Table Rides {
  id int [pk, increment]
  userId int
  location varchar
  name varchar
  description text
  price decimal
  speed int
  travelType varchar
  createdAt timestamp
  updatedAt timestamp
}
 
Table Bookings {
  id int [pk, increment]
  rideId int
  userId int
  startDate datetime
  endDate datetime
  createdAt timestamp
  updatedAt timestamp
}
 
Table Images {
  id int [pk, increment]
  rideId int
  url varchar
  createdAt timestamp
  updatedAt timestamp
}
 
Table Reviews {
  id int [pk, increment]
  userId int
  rideId int
  review text
  createdAt timestamp
  updatedAt timestamp
}

Ref: Rides.userId > Users.id
Ref: Reviews.userId > Users.id
Ref: Bookings.userId > Users.id
Ref: Images.rideId > Rides.id
Ref: Bookings.rideId - Rides.id
Ref: Reviews.rideId > Rides.id
```