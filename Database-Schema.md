# PostGres Database Schema

## **`users`**


|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id|integer|primary key
| email | string| user's unique email, null: false
|fname| string | user's first name, null:false
| lname| string| user's last name, null: false
| password_digest  |   string   |   User's password digest, generated with BCrypt. null:false |
|  session_token  | string    |     Unique session token, null:false   |

* username and session_token are indexed and unique.
* Each user has_many `routes`, `workouts`, `friends`, and `comments`

## **`Routes`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |Primary key|
| name         | string    | Name of run, null:false|
| description  |  text     | Description of run, null:false |
| creator_id   | integer   | Null:false|
| distance     | float     | Length of run in miles, null:false|
| route_metadata   |  string   | serialized JSON that stores route waypoints and data  
* `creator_id` references `users`

## **`Comments`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| author_id    | integer   | foreign key, users|
|commentable_id| integer   | foreign key, either routes, workouts, or comments (polymorphic)
| commentable_type| string | name of table comment belongs to
| body         | text      | comment body

* `author_id` references `users`
* `commentable_id` and `commentable_type` can reference `routes`, `workouts`, or `comments`

## **`Friends`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| user1_id     | integer   | foreign key, first user
|user2_id      | integer   | foreign key,second user

* user1 and user2 pair is indexed and unique

## **`Workouts`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| user_id      | integer   | foreign key, users
| route_id     | integer   | foreign key, routes
| date         | datetime  | time of run

* `user_id` references `users`
* `route_id` references `routes`

 

