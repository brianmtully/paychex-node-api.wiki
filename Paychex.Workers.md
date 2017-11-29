### Paychex.Workers.List(companyId, query) 
Returns an array of [Worker](https://github.com/brianmtully/paychex-node-api/wiki/Worker) objects for a specific company
```javascript
Paychex.Workers.list('XXXXX').then(function(workers){
  console.log(workers);
});
```
Optional query parameters
* givenName  
* familyName  
* legalLastFour
* searchStartDate
* searchEndDate
```javascript
Paychex.Workers.list('XXXXX', {familyName : 'Jones'}).then(function(workers){
  console.log(workers);
});
```