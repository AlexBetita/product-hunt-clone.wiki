### Database Schema
![image](https://user-images.githubusercontent.com/77173456/119115408-00112780-b9dc-11eb-8831-c380941010c6.png)

### SCHEMA

### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| full_name    | int | primary key, auto increment|
| username     | varchar(20)    |   not null |
| hashedPassword | varbinary   |    not null |
|email | varchar(320) | not null, unique|
|profileImage| varchar(200)| |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### stories
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|title| varchar(30)| not null|
|story| text| not null|
|liked| int||
|storyImage| text||
|views|int||
|author_id| int| not null|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* author_id references `users.id`

### followers
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| follower_user_id| int| not null|
| following_user_id| int| not null|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* follower_user_id references `users.id`
* folowing_user_id references `users.id`

### comments
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|comment| text||
|edited| boolean||
|user_id| int| not null|
|story_id|int| not null|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* user_id references `users.id`
* story_id references `stories.id`

### storylikes
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|user_id| int| not null|
|story_id| int| not null |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* user_id references `users.id`
* story_id references `stories.id`


