# PostGres Database Schema

## **`users`**


|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id|integer|primary key
| username | string| user's unique username   |
| password_digest  |   string   |   user's password digest, generated with BCrypt  |
|  session_token  | string    |     unique session token    |

## **`Routes`**
|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id           |integer    |primary key|
| name         | string    | name of run|
| description  |  text     | description of run |
| creator_id   | integer   | user id of person who created route |
| distance     | float     | length of run|
| route_url    | string    | link to route data  

## **`Comments`**

## **`Friends`**

## **`Runs`**

