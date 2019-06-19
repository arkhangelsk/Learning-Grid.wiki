## Rest parameter: 
* The rest operator always returns an array.
* It collects remaining arguments to a function and returns them as an array. In below example, notice that a and b are numbers but c is an array of all the arguments.

```javascript
function printAnArgument(a,b,...c){
    console.log(a);
    console.log(b);
    console.log(c);
}

printAnArgument(1,2,3,4,5);
```

**output:**
```
1
2
[ 3, 4, 5 ]
```

## Spread operator: 
* Allows iterables( arrays / objects / strings ) to be expanded into single arguments/elements.

```javascript
function sumValues(a,b,c){
    return a+b+c;
}

const arr = [1,2,3]
sumValues(...arr);

```