# Backend Routes

## HTML
* GET /
  * StaticPagesController#root

## API Endpoints

### **`Users`**
* `GET /users/:id` - Retrieves data for a particular user (:id)
  
* `POST /users`
  
* `DELETE /users/:id` - Deletes an account, but only if it belongs to the `current_user`

### **`Routes`**
* `GET /:user_id/routes` - Retrieve all routes owned by a particular user
* `GET /routes/:id` - Retrieves data for particular run
* `POST /routes/` - Adds a route to the database
* `DELETE /routes/:id` - Deletes a route as long as `current_user` is owner of route
* `PATCH /routes/:id` - Edit a route details

### **`Session`**
* `POST /session` - Logs in a user
* `DELETE /session` - Ends a session and logs out current user

### **`Friends`**
* `POST /friends` - Adds a friending between users
* `DELETE /friends/:id` - Removes a friending between users
### **`Comments`**
* `POST /comments` - Adds a comment to the database
* `DELETE /comments/:id` - Removes a comment from the database
* `PATCH /comments/:id` - Edits a comment

### **`Workouts`**
* `GET /:user_id/workouts` - Retrieve all of a user's workouts
* `GET /workouts/:id` - Retrieve details of single workout
* `POST /workouts` - Add a new workout to database
* `DELETE /workouts/:id` - Delete a workout 