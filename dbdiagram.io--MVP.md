table users{
  id int [pk, increment]
  full_name varchar(40) [not null]
  username varchar(20) [not null]
  hashedPassword varbinary [not null]
  email varchar(320) [not null, unique]
  headline varchar(40)
  website varchar(256)
  profileImage varchar(256)
  productsViewed int
  visits int
  
  deletedAt datetime
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table followings{
  id int [pk, increment]
  user_id int [not null, ref: < users.id]
  
  //polymorphic
  followableId int [not null]
  followableType string [not null]
  
  deletedAt datetime
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}


table products {
  id int [pk, increment]
  title varchar(40) [not null]
  thumbnail varchar(256)
  description text [not null]
  user_id int [not null, ref: > users.id]
  views int
  
  deletedAt datetime
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}


table discussions{
  id int [pk, increment]
  discussion varchar [not null]
  user_id int [not null, ref: > users.id]
  
  deletedAt datetime
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table comments {
  id int [pk, increment]
  comment varchar [not null]
  edited boolean
  user_id int [not null, ref: > users.id]
  
  //polymorphic
  commentableId int [not null]
  commentableType string [not null]
  
  deletedAt datetime
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}

table upvotes{
  id int [pk, increment]
  user_id int [not null, ref: > users.id]
  
  //polymorphic
  upvotableId int [not null]
  upvotableType string [not null]
  
  deletedAt datetime
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}


table productImages {
  id int [pk, increment]
  imageUrl varchar(256) [not null]
  product_id int [not null, ref: > products.id]
  
  deletedAt datetime
  created_at datetime [default: `now()`, not null]
  updated_at datetime [default: `now()`, not null]
}



Ref: "discussions"."id" < "discussions"."discussion"
