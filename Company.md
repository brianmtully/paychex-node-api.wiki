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

### company.payComponents() 
Returns an array of pay components that are configured for a company. Pay components are earnings and deductions which are used for payroll
```javascript
company.payComponents().then(function(payComponents){
  console.log(payComponents);
});
```

### company.organizations() 
Returns an array of organizations set up for company
```javascript
company.organizations().then(function(organizations){
  console.log(organizations);
});
```

### company.organization(organizationId) 
Returns an organization by organizationId
```javascript
company.organization('XXXXXX').then(function(organization){
  console.log(organization);
});
```

### company.jobTitles() 
Returns an array of job titles set up for company
```javascript
company.jobTitles().then(function(jobTitles){
  console.log(jobTitles);
});
```

### company.jobTitle(jobTitleId) 
Returns a job title by jobTitleId
```javascript
company.jobTitle('XXXXXX').then(function(jobTitle){
  console.log(jobTitle);
});
```

### company.workStatuses() 
Returns an array of work statuses set up for company
```javascript
company.workStatuses().then(function(workStatuses){
  console.log(workStatuses);
});
```

### company.workStatus(workStatusId) 
Returns a work status by workStatusId
```javascript
company.workStatus('XXXXXX').then(function(workStatus){
  console.log(workStatus);
});
```

### company.workers(query) 
Returns an array of [Worker](https://github.com/brianmtully/paychex-node-api/wiki/Worker) objects for company
```javascript
company.workers().then(function(workers){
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
company.workers({familyName : 'Jones'}).then(function(workers){
  console.log(workers);
});
```
