Welcome to the CollabNote wiki!

# Database

```bash
 mongo -u admin -p <password> <ip>/<port>/collabnote
```

List all uploaded media

```
db.media.find({},{mediaid: 1})
```

