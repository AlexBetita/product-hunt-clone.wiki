### Database Schema
![image](https://user-images.githubusercontent.com/77173456/119290595-a4c07e80-bc01-11eb-99dd-2e98f2a01690.png)

### SCHEMA

#Todo:
--Update discussion image to include text message

### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| fullName    | varchar(40) | not null|
| username     | varchar(20)    |   not null |
| hashedPassword | varbinary   |    not null |
|email | varchar(320) | not null, unique|
|headline| varchar(40)| |
|website| varchar(256)| |
|profileImage| varchar(256)| |
|productsViewed| int| default 0|
|visits| int| default 0|
|deletedAt| datetime| |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### followings
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|userId| int | not null, FK(references: < users.id)|
|followableId| int| not null|
|followableType| int| not null|
|deletedAt| datetime| |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* followableId references `users.id` || `collections.id`
* followableType = `user` || `collection`

### products
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| title| varchar(40)| not null|
| thumbnail| varchar(256)||
| description| text |not null|
|views| int| default 0|
|userId|int| not null, FK(references: > users.id)|
|deletedAt| datetime||
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* userId references `users.id`

### discussions
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|discussion| varchar(100)| not null|
|messages| text | |
|views| int | default 0|
|userId| int| not null, FK(references > users.id) |
|deletedAt| datetime||
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* userId references `users.id`

### comments
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|comment| text| not null|
|edited| boolean|default false|
|userId| int| not null|
|commentableId|int| not null|
|commentableType|string| not null|
|deletedAt| datetime||
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* userId references `users.id`
* commentableId references `products.id` || `comments.id` || `discussions.id`
* commentableType references `product` || `comment` || `discussion`

### upvotes
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|userId| int| not null, FK(references > users.id)|
|upvoteableId| int| not null |
|upvoteableType| string| not null |
|deletedAt| datetime||
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* userId references `users.id`
* upvoteableId references `products.id` || `comments.id` || `discussions.id`
* upvoteableType references `product` || `comment` || `discussion`

### productImages
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|imageUrl| varchar(256)| not null|
|productId| int| not null, FK(references > products.id)|
|deletedAt| datetime||
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* productId references `products.id`

### discussionIndex
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|discussion| varchar(100)| not null, unique|
|discussionId| int| not null, FK(references > products.id)|
|deletedAt| datetime||
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

