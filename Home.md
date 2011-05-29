Welcome to the todolist wiki!

- **create -> POST** /collection
- **read   -> GET** /collection[/id]
- **update -> PUT** /collection/id
- **delete -> DELETE** /collection/id


```class RESTfulHandler(webapp.RequestHandler):
    def get(self, id):
        ...
```
