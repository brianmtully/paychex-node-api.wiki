### First you must have a worker object instance

```javascript
var worker;
Paychex.Workers.get('XXXXXX').then(function(w){
  worker = w;
  return worker;
});
```

### worker.update(update) 
Update a worker
Returns the updated worker
```javascript
worker.update({employmentType : 'FULL_TIME'}).then(function(worker){
  console.log(worker);
});
```

### worker.communications() 
Get communications
Returns an array of communications for a worker
```javascript
worker.communications().then(function(communications){
  console.log(communications);
});
```

### worker.communications(communication) 
Add a communication
Returns a communication
```javascript
worker.communications().then(function(communications){
  console.log(communications);
});
```

### worker.communication(communicationId) 
Get a communication by communicationId
Returns a communication
```javascript
worker.communication('XXXXXX').then(function(communication){
  console.log(communication);
});
```

### worker.communication(communicationId, update) 
Update a communication
Returns a communication
```javascript
worker.communication('XXXXXX',{}).then(function(communication){
  console.log(communication);
});
```

### worker.deleteCommunication(communicationId) 
Delete a communication by communicationId
```javascript
worker.deleteCommunication('XXXXXX').then(function(result){
  console.log(result);
});
```

### worker.compensation() 
Get information about a workers compensation
```javascript
worker.compensation().then(function(compensation){
  console.log(compensation);
});
```

### worker.payRates() 
Get Workers compensation pay rates profile
```javascript
worker.payRates().then(function(payRates){
  console.log(payRates);
});
```

### worker.payRates(data) 
Add a pay rate
Returns he single newly added workers compensation rate.
```javascript
worker.payRates(data).then(function(payRate){
  console.log(payRate);
});
```

### worker.communication(communicationId) 
Get a communication by communicationId
Returns a communication
```javascript
worker.communication('XXXXXX').then(function(communication){
  console.log(communication);
});
```

### worker.communication(communicationId, update) 
Update a communication
Returns a communication
```javascript
worker.communication('XXXXXX',{}).then(function(communication){
  console.log(communication);
});
```

### worker.deleteCommunication(communicationId) 
Delete a communication by communicationId
```javascript
worker.deleteCommunication('XXXXXX').then(function(result){
  console.log(result);
});
```
