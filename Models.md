## User Model

The user model will handle any requests that we need to make to the database  
All of these methods return promises from the dbConnector

### Structure
The User Model exists to mimic the model of the database
A model has:  
* username
* password
* email
* uid
* auth


### Private Methods
*create*: Put a new user into the database. In order to do this, the user object must have:
 * username
 * password (hashed)
 * email  

**On error** If the username already exists, a "Username already exists" error will be returned.  
**On success** nothing will be returned.

*getId*: Get the uid of a user.  The User object must have a username.  
**On success** The uid will be returned

*getRooms*: Get the rids associated with a user.  The user object must have a uid.  
**On success** a list of room ids will be returned

*update*: Update an existing user in the database.  A user object with the updated credentials is required to update.  The update will occur based on uid.  
**On success** nothing will be returned

*delete*: Delete a user from the database.  The user object must have a uid.  
**On success** nothing will be returned

*createAuthToken*: Put an auth token into the database.  The user object must have a uid and an auth  
**On success** Nothing will be returned

*getAuthToken*: Get the auth token associated with a user.  The user object must have a uid.  
**On success** return the auth token

### Public Methods
*getByUsername*: Get a user object by the username.  
**On success**: return the uid, username, and email

*getById*: Get a user object by the uid.  
**On success**: return the uid, username, and email

*getHash*: Get the hashed password from the database by username.  
**On success**: return the hashed password of the user

*getByAuthToken*: Get a user object by the auth token.  
**On success**: return the uid, username, and email associated with the username
