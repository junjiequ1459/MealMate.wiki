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
| address      | string  |not null |
| city         | string  |not null |
| state        | string  |not null |
| postal_code  | string  |not null |
| latitude     | float   |not null |
| longitude    | float   |not null |
| stars        | int     |not null |
| review_count | int     |not null |
| is_open      | int     |not null |
| attributes   | obj     |not null |
| categories   | string  |not null |
| hours        | obj     |




## Reviews 

| Column Name  | DataType       |Details       |
| -------------| ------------- | ------------- |
| id              | bigint  |not null, primary key  |
| ratings         | float   |not null|
| body            | textbox |
| useful_count    | int     |not null |
| funny_count     | int     |not null |
| cool_count      | int     |not null |
| author_id       | int     |not null ,unique|
| business_id     | int     |not null |

