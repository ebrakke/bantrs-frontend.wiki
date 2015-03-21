## Structure

**URL:** http://api.bantrs.com

**Example:** http://api.bantrs.com/room/discover?lat=12&lng=15

### Envelope

Every response is contained by an envelope. That is, each response has a predictable set of keys with which you can expect to interact:

```json
{
    "meta": {
        "code": 200
    },
    "data": ...
}
```

**meta**

The meta key is used to communicate extra information about the response to the developer. If all goes well, you'll only ever see a code key with value 200. However, sometimes things go wrong, and in that case you might see a response like:

```json
{
    "meta": {
        "code": 400,
        "errorMessage": "Must provide venue name."
    }
}
```

**data**

The data key is where you will find the data response to your request.