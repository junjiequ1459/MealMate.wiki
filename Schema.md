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

* id: a unique identifier for the user,
* username: a string representing the username of the user, indexed and unique
* email: a string representing the email of the user, indexed and unique
* fname: a string representing the first name of the user, not null
* lname: a string representing the last name of the user, not null
* zipcode: a string representing the zip code of the user, not null
* password_digest: a string storing the password digest, not null
* session_token: a string representing a session token for the user, indexed and unique
* created_at: a datetime field indicating when the user was created, not null
* updated_at: a datetime field indicating when the user was last updated, not null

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

* business_id: a unique identifier of the business.
* name: the name of the business.
* address: the street address of the business.
* city: the city where the business is located.
* state: the state where the business is located.
* postal_code: the postal code of the business.
* latitude: the latitude of the business.
* longitude: the longitude of the business.
* stars: the rating of the business.
* review_count: the number of reviews for the business.
* is_open: a flag indicating whether the business is currently open (1) or closed (0).
* attributes: a hash of additional attributes of the business.
* categories: a list of categories describing the type of business.
* hours: a hash of the hours of operation for the business.


## Reviews 

| Column Name  | DataType       |Details       |
| -------------| ------------- | ------------- |
| id              | bigint  |not null, primary key  |
| ratings         | float   |not null|
| body            | textbox |
| useful_count    | int     |not null |
| funny_count     | int     |not null |
| cool_count      | int     |not null |
| business_id     | int     |not null|foreign_key|indexed|
| author_id       | int     |not null|foreign_key|indexed|

## Favorite Reviews

| Column Name  | DataType       |Details       |
| -------------| ------------- | ------------- |
| id                | bigint  |not null, primary key  |
| user_id       | int   |not null|foreign_key|indexed|
| review_id         | int   |not null|foreign_key|indexed|

