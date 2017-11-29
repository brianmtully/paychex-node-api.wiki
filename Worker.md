### First you must have a worker object instance

```javascript
var worker;
Paychex.Workers.get('XXXXXX').then(function(w){
  worker = w;
  return worker;
});
```

### company.communications() 
Returns an array of communications for a worker
```javascript
worker.communications().then(function(communications){
  console.log(communications);
});
```