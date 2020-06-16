# PostGres Database Schema

## **`users`**


|  Column Name | Data Type | Details |
|--------------|-----------|---------|
| id|integer|primary key
| username | string| user's unique username   |
| password_digest  |   string   |   user's password digest, generated with BCrypt  |
|  session_token  | string    |     unique session token    |