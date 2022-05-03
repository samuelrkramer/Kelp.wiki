# Diagram
![DB Schema](https://github.com/samuelrkramer/Kelp/raw/master/dbschema.jpeg)
### ^ Out of date compared to code below ^

## Code
For use at https://dbdiagram.io/
```
// Kelp!
Table users {
  id int [pk, increment] // auto-increment
  username varchar(30)
  email varchar(255)
  hashedPassword varchar(60)
  created_at timestamp
  updatedAt timestamp
}

Table businesses {
  id int [pk, increment]
  ownerId int [ref: > users.id]
  title varchar(255)
  description text
  imgUrl varchar(255)
  address varchar(255)
  city varchar(255)
  state varchar(2)
  zipCode varchar(5)
  lat decimal(10,7)
  lng decimal(10,7)
  created_at timestamp
  updatedAt timestamp
 }

Table reviews {
  id int [pk, increment]
  userId int [ref: > users.id]
  businessId int [ref: > businesses.id]
  rating int
  answer text
  imgUrl varchar(255)
  created_at timestamp
  updatedAt timestamp
}
```