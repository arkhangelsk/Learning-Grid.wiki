**Search for specific pattern (literal match) by giving exact string**
```
let myString = "Hello, Welcome to STT!";
let myRegex = /STT/;
let result = myRegex.test(myString); 
```
**Search for multiple patterns using OR operator `|`**

For example, if you want to match "true" or  "false", the regex youuse is /true|false/

```
let carString = "Tom has a pet cat.";
let carRegex = /Honda|Toyota|Nissan/; 
let result = carRegex.test(carString);

```

**Ignore Case while matching a pattern by using `i` flag**
```
let myString = "Software Testing Trends";
let sttRegex = /testing/i; 
let result = sttRegex.test(myString);

```

**How to extract matched value?**

Use .match()method. You need to apply the method on a string and pass in the regex inside the parentheses.

```
let sttStr = "Welcome to STT";
let sttRegex = /stt/i;
sttStr.match(sttRegex);
// Returns ["STT"]

```
