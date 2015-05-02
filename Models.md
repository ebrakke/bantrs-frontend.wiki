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


### Private Methods
*create*: Put a new user into the database. In order to do this, the user object must have:
 * username
 * password (hashed)
 * email  

**On error** return the DB error.  
**On success** nothing will be returned.

*update*: Update an existing user in the database.  A user object with the updated credentials is required to update.  The update will occur based on uid.  

*updateAuth*: When user updates their password, they will also have to update their auth token.  This will update the user's bantrsauth in the DB/

*createAuthToken*: Put an auth token into the database.  The user object must have a uid and an auth.  

*getAuthToken*: Get the auth token associated with a user. The user object must have a uid.  

### Public Methods
*getByUsername*: Get a user object by the username.  
**On success**: return the uid, username, and email

*getById*: Get a user object by the uid.  
**On success**: return the uid, username, and email

*getHash*: Get the hashed password from the database by username.  
**On success**: return the hashed password of the user

*getByAuthToken*: Get a user object by the auth token.  
**On success**: return the uid, username, and email associated with the username
