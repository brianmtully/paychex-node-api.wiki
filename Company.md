### First you must have a company object

```javascript
var company;
Paychex.Companies.get('XXXXXX').then(function(comp){
  company = comp;
  return company;
});
```

### company.payPeriods() 
Returns an array of pay periods for the company
```javascript
company.payPeriods().then(function(payPeriods){
  console.log(payPeriods);
});
```
