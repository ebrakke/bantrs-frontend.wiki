## User Controller
This file will descibe all of the user controller actions

**Create**: This method will insert a new user into the database

A **username**, **password**, and **email address** should be supplied.  It should return
```json
{
    "username": "tyler",
    "uid": "0603152c09e0d7e37ad35bf8105df067",
    "email": "tylerwaltze@gmail.com"
}
```

**Update**: This method will update an existing user in the database.  The user will first have to supply an **authToken** and be a valid user.

A combination of new **username**, **password**, and **email** should be supplied. It should return
```json
{
    "username": "twaltze",
    "uid": "0603152c09e0d7e37ad35bf8105df067",
    "email": "twaltze@gmail.com"
}
```

**getByUsername/Id**: This method will take in either a **username** or the **uid**.  It should return the user and a list of rooms he is associated with.
```json
{
    "username": "tyler",
    "uid": "0603152c09e0d7e37ad35bf8105df067",
    "email": "tylerwaltze@gmail.com",
    "rooms": ["955d0efbfe995480798028ee9637f130", "3858f62230ac3c915f300c664312c63f"]
}
```
**Delete**:
