Welcome to the todolist wiki!

- **read   -> GET** /collection[/id]
- **create -> POST** /collection
- **update -> PUT** /collection/id
- **delete -> DELETE** /collection/id


```
class RESTfulHandler(webapp.RequestHandler):
    def get(self, id):
        ...
    def post(self, id):
        ...
    def put(self, id):
        ...
    def delete(self, id):
        ...
```
