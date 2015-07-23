## Resources
* user
* room
* comment

### user
**GET: /user/search/:fragment**  
Search for users who belong to bantrs that have and email like the supplied email fragment.  
Will only return values when the result set is less than 5 users.
```json
{
	"meta": {
		"code": 200
	},
	"data": [
		{
			"uid": "someuid",
			"username": "erik",
			"email": "erik@bantrs.com"
		},
		{
			"uid": "someotheruid",
			"username": "erikB",
			"email": "erikB@gmail.com"
		}
	]
}
```

**GET: /user/:username**

Get basic information about a user.

* username : username of user to retrieve.

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "uid": "0603152c09e0d7e37ad35bf8105df067",
        "username": "tyler",
        "email": "tylerwaltze@gmail.com",
        "rooms": ["955d0efbfe995480798028ee9637f130", "3858f62230ac3c915f300c664312c63f"]
    }
}
```

**GET: /user/:username/rooms**

Get rooms user :username is a member of.

* username : username of user to retrieve.
* archived : Get only rooms a user has archived. _Optional_

```json
{
    "meta": {
        "code": 200
    },
    "data": [
        {
            "rid": "955d0efbfe995480798028ee9637f130",
            "title": "Meerkat Raises $12M From Greylock At A $40M Valuation",
            "location": {
                "lat": 42.6915,
                "lng": -83.3876,
                "radius": 500
            },
            "author": {
                "uid": "0603152c09e0d7e37ad35bf8105df067",
                "username": "tyler",
                "email": "tylerwaltze@gmail.com",
            },
            "topic": {
                "type": "url",
                "content": "http://techcrunch.com/2015/03/20/live-now-meerkat-raises-12m-from-greylock-at-a-40m-valuation"
            },
            "members": 36,
            "newComments": 4,
            "member": true,
            "archived": false,
            "createdAt": "2015-03-21 09:30:26.123+07:00"
        }
    ]
}
```

**POST: /user**

Create a user.

* username : Username of user.
* password : Password of user.
* email : Email of user.

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "user": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com"
        },
        "authToken": "c6661bce231c16208b2c8bd8e6e17d8c51ef392ad3a5d61bc80bd9f4ada30e54"
    }
}
```

**POST: /user/auth**

Authenticate a user and their credentials.

* username : Username of user.
* password : Password of user.

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "user": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com"
        },
        "authToken": "c6661bce231c16208b2c8bd8e6e17d8c51ef392ad3a5d61bc80bd9f4ada30e54"
    }
}
```

**POST: /user/me**

Update authorized user. _Requires authorized user._

* username : New username. _Optional_
* password : New password. _Optional_
* email : New email. _Optional_

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "user": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com"
        },
        "authToken": "c6661bce231c16208b2c8bd8e6e17d8c51ef392ad3a5d61bc80bd9f4ada30e54"
    }
}
```

***

### comment

**GET: /comment/:id**

Get a comment object. _Requires authorized user._

* id : ID of comment to retrieve.

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "cid": "bb5cc2bbd90a5d9bb81ce454d66d940c",
        "room": {
            "rid": "955d0efbfe995480798028ee9637f130",
            "title": "Meerkat Raises $12M From Greylock At A $40M Valuation",
            "location": {
                "lat": 37.336382,
                "lng": -121.888049
            },
        },
        "author": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com",
        },
        "createdAt": "2015-03-21 09:30:26.123+07:00",
        "comment": "Hopefully Meerkat will do better than Josh's other recent investment"
    }
}
```

**POST: /comment**

Create a comment. _Requires authorized user._

* comment : Comment the user is posting.
* room : rid of room the comment is being posted to.

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "cid": "bb5cc2bbd90a5d9bb81ce454d66d940c",
        "room": {
            "rid": "955d0efbfe995480798028ee9637f130",
            "title": "Meerkat Raises $12M From Greylock At A $40M Valuation",
            "location": {
                "lat": 37.336382,
                "lng": -121.888049,
                "radius": 500
            },
        },
        "author": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com",
        },
        "createdAt": "2015-03-21 09:30:26.123+07:00",
        "comment": "Hopefully Meerkat will do better than Josh's other recent investment"
    }
}
```

***

### room

**GET: /room/:id**

Get basic information about a room.

* id : ID of room to retrieve.

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "rid": "955d0efbfe995480798028ee9637f130",
        "title": "Meerkat Raises $12M From Greylock At A $40M Valuation",
        "location": {
            "lat": 42.6915,
            "lng": -83.3876,
            "radius": 500
        },
        "author": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com",
        },
        "topic": {
            "type": "url",
            "content": "http://techcrunch.com/2015/03/20/live-now-meerkat-raises-12m-from-greylock-at-a-40m-valuation"
        },
        "members": 36,
        "newComments": 4,
        "member": true,
        "archived": false,
        "createdAt": "2015-03-21 09:30:26.123+07:00"
    }
}
```

**GET: /room/:id/comments**

Get room :id's comments.

* id : rid of room to retrieve.
* before : All comments returned will be posted before this datetime. _Optional_
* after : All comments returned will be posted after this datetime. _Optional_
* limit : Max number of comments to return. _Optional_

```json
{
    "meta": {
        "code": 200
    },
    "data": [
        {
            "cid": "bb5cc2bbd90a5d9bb81ce454d66d940c",
            "rid": "955d0efbfe995480798028ee9637f130",
            "author": {
                "uid": "0603152c09e0d7e37ad35bf8105df067",
                "username": "tyler",
                "email": "tylerwaltze@gmail.com",
            },
            "createdAt": "2015-03-21 09:30:26.123+07:00",
            "comment": "Hopefully Meerkat will do better than Josh's other recent investment"
        }
    ]
}
```

**GET: /room/:id/members**

Get room :id's members.

* id : rid of room to retrieve.

```json
{
    "meta": {
        "code": 200
    },
    "data": [
        {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com",
        }
    ]
}
```

**GET: /room/discover**

Get rooms the designated lat/lng fall within.

* lat : Latitude of location to search from.
* lng : Longitude of location to search from.
* limit : Max number of venues to return. _Optional_

```json
{
    "meta": {
        "code": 200
    },
    "data": [
        {
            "rid": "955d0efbfe995480798028ee9637f130",
            "title": "Meerkat Raises $12M From Greylock At A $40M Valuation",
            "location": {
                "lat": 42.6915,
                "lng": -83.3876,
                "radius": 500
            },
            "author": {
                "uid": "0603152c09e0d7e37ad35bf8105df067",
                "username": "tyler",
                "email": "tylerwaltze@gmail.com",
            },
            "topic": {
                "type": "url",
                "content": "http://techcrunch.com/2015/03/20/live-now-meerkat-raises-12m-from-greylock-at-a-40m-valuation"
            },
            "members": 36,
            "newComments": 4,
            "member": true,
            "archived": false,
            "createdAt": "2015-03-21 09:30:26.123+07:00"
        }
    ]
}
```

**POST: /room**

Create a room. _Requires authorized user._

* title : Title of room.
* topic : Room's topic
* lat : Latitude of room.
* lng : Longitude of room.
* radius : Radius from lat and lng that room will be available to.

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "rid": "955d0efbfe995480798028ee9637f130",
        "title": "Meerkat Raises $12M From Greylock At A $40M Valuation",
        "location": {
            "lat": 42.6915,
            "lng": -83.3876,
            "radius": 500
        },
        "author": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com",
        },
        "topic": {
            "type": "url",
            "content": "http://techcrunch.com/2015/03/20/live-now-meerkat-raises-12m-from-greylock-at-a-40m-valuation"
        },
        "members": 36,
        "newComments": 4,
        "member": true,
        "archived": false,
        "createdAt": "2015-03-21 09:30:26.123+07:00"
    }
}
```

**POST: /room/:id**

Update a room. _Requires authorized user._

* rid : rid of room to update
* title : Title of room. _Optional_
* radius : Radius from lat and lng that room will be available to. _Optional_

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "rid": "955d0efbfe995480798028ee9637f130",
        "title": "Meerkat Raises $12M From Greylock At A $40M Valuation",
        "location": {
            "lat": 42.6915,
            "lng": -83.3876,
            "radius": 500
        },
        "author": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com",
        },
        "topic": {
            "type": "url",
            "content": "http://techcrunch.com/2015/03/20/live-now-meerkat-raises-12m-from-greylock-at-a-40m-valuation"
        },
        "members": 36,
        "newComments": 4,
        "member": true,
        "archived": false,
        "createdAt": "2015-03-21 09:30:26.123+07:00"
    }
}
```

**POST: /room/:id/join**

Join a room. _Requires authorized user._

* lat : Latitude of the user attempting to join room :id.
* lng : Longitude of the user attempting to join room :id.

```json
{
    "meta": {
        "code": 200
    },
    "data": {
        "rid": "955d0efbfe995480798028ee9637f130",
        "title": "Meerkat Raises $12M From Greylock At A $40M Valuation",
        "location": {
            "lat": 42.6915,
            "lng": -83.3876,
            "radius": 500
        },
        "author": {
            "uid": "0603152c09e0d7e37ad35bf8105df067",
            "username": "tyler",
            "email": "tylerwaltze@gmail.com",
        },
        "topic": {
            "type": "url",
            "data": "http://techcrunch.com/2015/03/20/live-now-meerkat-raises-12m-from-greylock-at-a-40m-valuation"
        },
        "members": 36,
        "newComments": 4,
        "member": true,
        "archived": false,
        "createdAt": "2015-03-21 09:30:26.123+07:00"
    }
}
```

**POST: /room/:id/archive**

Archive a room a user is a member of. _Requires authorized user._

```json
{
    "meta": {
        "code": 200
    },
    "data": null
}
```