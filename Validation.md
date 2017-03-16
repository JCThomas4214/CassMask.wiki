```js
var ModelScehma = new cassmask.Schema({
  // declare schema type values
  id:{
    type: cassmask.UUID,
    default: uuid()
  },
  name: {
    type: cassmask.TEXT,
    required: true,
    validate: (name, next) => {
      if(name.length >= 5) next();
      else next('name is not long enough!');
    }
  },
  points: cassmask.INT,
  keys: ['id', 'name']
});

// You can also...
// ModelSchema.validate('name', function(name, next) {
//   if(name.length >= 5) next();
//   else next('name is not long enough!');
// });

module.exports = cassmask.model<IModelSchema>('Model', new ModelSchema());
```