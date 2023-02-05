## USERS
| Column Name  | DataType       |Details       |
| -------------| ------------- | ------------- |
| id           | bigint  |not null, primary key  |
| username     | string  |not null, indexed, unique  |
| email        | string  |not null, indexed, unique  |
| fname        | string  |not null|
| lname        | string  |not null|
| zipcode      | string  |not null|
| password_digest|string |not null |
| session_token| string  |not null, indexed, unique  |
| created_at   | datetime|not null |
| updated_at   |datetime |not null 

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many saved resturants
* has_many reviews

## Business 

| Column Name  | DataType       |Details       |
| -------------| ------------- | ------------- |
| id           | bigint  |not null, primary key  |
| business_id  | string  |not null|
| name         | string  |not null, indexed, unique  |
| address      | string  |not null|
| state        | string  |not null |
| postal_code  | string  |not null |
| ratings      | int     |not null |
| ratings      | int     |not null |
| coordinates  | obj     |not null |
| price        |int      |not null |
| location     |obj      |not null |
| phone        |string   |not null |
| distance     |int      |not null |



## Reviews 

| Column Name  | DataType       |Details       |
| -------------| ------------- | ------------- |
| id           | bigint  |not null, primary key  |
| Stars        | int  |not null, indexed, unique  |
| comments        | textbox  |not null, indexed, unique  |
| useful_count    | int  |not null |
| funny_count     | int  |not null,indexed, unique  |
| cool_count      | int     |not null |
