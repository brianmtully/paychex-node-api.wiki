### Paychex.Companies.List() 
Returns an array of [Company](https://github.com/brianmtully/paychex-node-api/wiki/Company) objects that your application has been granted with some level of access
```javascript
Paychex.Companies.list().then(function(companies){
  console.log(companies);
});
```

### Paychex.Companies.get(companyId) 
Get a company by companyId  
Returns an instance of a [Company](https://github.com/brianmtully/paychex-node-api/wiki/Company)
```javascript
Paychex.Companies.get('XXXXXX').then(function(company){
  console.log(company);
});
```

### Paychex.Companies.getByDisplayId(displayId) 
Get a company by displayId  
Returns an instance of a [Company](https://github.com/brianmtully/paychex-node-api/wiki/Company)
```javascript
Paychex.Companies.getByDisplayId('XXXXXX').then(function(company){
  console.log(company);
});
```
