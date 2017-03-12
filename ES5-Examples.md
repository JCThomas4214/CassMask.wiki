ES5 Schema/Model Example

```js
var cassmask = require('cassmask');

var Model = cassmask.model('Model', new cassmask.Schema({
  col1: {
    type: cassmask.UUID,
    default: uuid()
  },
  col2: {
    type: cassmask.TIMEUUID,
    default: now()
  },
  col3: {
    type: cassmask.TIMESTAMP,
    default: toTimeStamp(now())
  },
  col4: {
    type: cassmask.TEXT,
    validate: (col4, next) => {
      if(col4.length > 5) next();
      else next('col4 is not long enough!');
    }
  },
  cal5: cassmask.INT,
  // Primary Keys (Partition & Clustering Column)
  keys: ['col1', 'col2'];
}));

Model.validate('col5', function(col5, next) {
  if(col5 >= 5) next();
  else next('col5 value not large enough!');
});

Model.pre('create', function(next, err) {
  this.col4 += ' test pre hook!';
  next();
});

module.exports = Model;
```