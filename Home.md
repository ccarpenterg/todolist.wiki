From the Backbone.js documentation:

- **read   -> GET** /collection[/id]
- **create -> POST** /collection
- **update -> PUT** /collection/id
- **delete -> DELETE** /collection/id

So I've created RESTful handler with a [function](http://code.google.com/intl/en/appengine/docs/python/tools/webapp/requesthandlers.html) for each HTTP method:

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
