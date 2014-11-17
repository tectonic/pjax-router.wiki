Bundling all your code together probably isn't the best idea. Route management can get rather clogged if you have a complex application. In this example, we'll look at how best to structure the application so that our route handlers work within their own modules, and we'll have our routes.js file point successful route matches to those handlers.

```javascript
(function() {
  'use strict';
  
  var route = Tectonic.Pjax.Router;
  
  route.get('users/create', MyApp.Users.form);
  route.get('users', MyApp.Users.list);
  route.post('users', MyApp.Users.created);
  route.delete('users/:id', MyApp.users.deleted);
})();
```

Here you can see we're defining two new routes that will respond to GET /users/create/ and POST /users/ and execute the required handlers. In this use-case, we may want to setup maybe an email uniqueness check for the form (GET /users/create/), or maybe store some user information after a user is created. In either case, it's now very easy to setup these custom handlers for specific routes using PJAX.