## User Model

The user model will handle any requests that we need to make to the database

### Initialize
```javascript
var user = new UserModel(userData);
```
This will create a user object with the supplied *username*, *password*, and *email* given in the *userData* object.

### Methods
**Create**: We want to create a user in the database.  
