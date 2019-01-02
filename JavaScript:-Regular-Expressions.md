**Search for specific pattern by giving exact string**
```
let myString = "Hello, Welcome to STT!";
let myRegex = /STT/;
let result = myRegex.test(myString); 
```
**Search for multiple patterns using OR operator |**

For example, if you want to match "true" or  "false", the regex youuse is /true|false/

```
let carString = "Tom has a pet cat.";
let carRegex = /Honda|Toyota|Nissan/; 
let result = carRegex.test(carString);

```
