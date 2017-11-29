### First you must have a company object

```javascript
var company;
Paychex.Companies.get('XXXXXX').then(function(comp){
  company = comp;
  return company;
});
```

