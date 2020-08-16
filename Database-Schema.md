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
* Each user has_one_attached `profile_picture` (Optional)

## **`routes`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |Primary key|
| name         | string    | Name of route, null:false|
| activity     | string    | Activity type, null:false
| description  |  text     | Description of route |
| creator_id   | integer   | Null:false|
| distance     | float     | Length of run in meters, null:false|
| route_data   |  string   | Serialized JSON that stores route waypoint coordinates, null:false
| image_url    | string    | Url for static google maps request

* `creator_id` references `users`
* activity is indexed and can be of type:
  * "Run"
  * "Bike Ride"
  * "Walk"
  * "Hike"
  * "Other"

## **`comments`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| author_id    | integer   | foreign key, users|
|commentable_id| integer   | foreign key, either routes, workouts, or comments (polymorphic)
| commentable_type| string | name of table comment belongs to
| body         | text      | comment body

* `author_id` references `users`
* `commentable_id` and `commentable_type` can reference `routes`, `workouts`, or `comments`


## **`workouts`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| name         | string    | can be null
| user_id      | integer   | foreign key, users
| route_id     | integer   | foreign key, routes
| start_datetime| datetime | time of activity, null:false
| duration     | integer   | duration of activity in seconds, null:false
| activity     | string    | workout type, see note below; null:false
| notes        | text      | notes, can be null 

* `user_id` references `users`
* `route_id` references `routes`
* activity can be of type:
  * "Run"
  * "Bike Ride"
  * "Walk"
  * "Hike"
  * "Other"

 

