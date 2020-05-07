Plugins are useful ways to abstract code from a user and make it easy for them to gain functionality with little to no code.

As an example, 
```js
let mongo = new Dimension.MongoDB('mongodb://localhost:27017/dimensions');
myDimension.use(mongo)
```
is how simple it becomes to integrate a scalable database and user authentication and login API straight into your dimension through the use of a plugin.

## Developing a Plugin