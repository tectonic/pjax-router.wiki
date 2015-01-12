The default behaviour when registering routes is to have your callback called once a request has returned from the server. However, you may wish to execute some code before a request has been sent. This can be managed via the options object that you can pass along with your routes:

```javascript
var router = Tectonic.Pjax.Router;

router.get('users', UsersBeforeCallback, {when: 'before'});
router.get('users', UsersAfterCallback, {when: 'after'}); // default behaviour
```

When a request is made to /users/, your callback will be called BEFORE any request is actually made to the server. It's important to note also that this callback will be executed even if the request response has been cached by jquery-pjax. This is to ensure that elements.etc. are correctly bound to, which will have been removed since the last time the PJAX request was made.