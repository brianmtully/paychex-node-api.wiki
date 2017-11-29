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

### Paychex.Workers.get(workerId) 
Get a worker by workerId  
Returns an instance of a [Worker](https://github.com/brianmtully/paychex-node-api/wiki/Worker)
```javascript
Paychex.Workers.get('XXXXXX').then(function(worker){
  console.log(worker);
});
```

### Paychex.Workers.getByEmployeeId(companyId, employeeId) 
Get a worker by companyId and employeeId 
Returns an instance of a [Worker](https://github.com/brianmtully/paychex-node-api/wiki/Worker)
```javascript
Paychex.Workers.getByEmployeeId('companyId', 'employeeId').then(function(worker){
  console.log(worker);
});
```

### Paychex.Workers.update(workerId, update) 
Update a worker
Returns an instance of a [Worker](https://github.com/brianmtully/paychex-node-api/wiki/Worker)
```javascript
Paychex.Workers.update('XXXXXX', {employmentType : 'FULL_TIME'}).then(function(worker){
  console.log(worker);
});
```