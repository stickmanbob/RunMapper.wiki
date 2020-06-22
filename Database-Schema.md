# PostGres Database Schema

## **`users`**


|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id|integer|primary key
| email | string| user's unique email, null: false
|first_name| string | user's first name, null:false
| last_name| string| user's last name, null: false
| password_digest  |   string   |   user's password digest, generated with BCrypt. Null:false |
|  session_token  | string    |     unique session token. Null:false   |

username and session token are indexed and unique.

## **`Routes`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| name         | string    | name of run|
| description  |  text     | description of run |
| creator_id   | integer   | foreign key, users |
| distance     | float     | length of run|
| route_metadata   |  string   | serialized JSON that stores route waypoints and data  

## **`Comments`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| author_id    | integer   | foreign key, users|
|commentable_id| integer   | foreign key, either posts or comments (polymorphic)
| commentable_type| string | name of table comment belongs to
| body         | text      | comment body


## **`Friends`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| user1_id     | integer   | foreign key, first user
|user2_id      | integer   | foreign key,second user

user1 and user2 pair is unique.

## **`Workouts`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| user_id      | integer   | foreign key, users
| route_id     | integer   | foreign key, routes
| date         | datetime  | time of run

This table pertains to individual completed runs logged by a user, separate from created routes. 

