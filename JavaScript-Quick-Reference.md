## Data Types in JavaScript

* There are seven fundamental data types in JavaScript:

  Number, String, Boolean, Null, Undefined, Symbol, Object

* The typeof keyword returns the data type of a value.

```javascript
const num = 100;
console.log(typeof num); //output: number 
```

## var, let & const

**var:**

* The var keyword is used in pre-ES6 versions of JS.

```javascript
var status = 'Passed';
```

**let:** 

```javascript
let status = 'Passed';
let empNumber;
```

* If no value is assigned to a variable that is declared using the let keyword, it will automatically have a value of undefined.

**const:** 

```javascript
const color = 'Blue';
```

* Constant variables must be assigned a value at the time of declaration. If we declare a const variable without a value, it will result in SyntaxError.
* A const variable cannot be reassigned as it is constant. If we try to reassign a const variable, it will result in a TypeError.

## Template Strings/Template Literals:

* JavaScript Template literals are the Literals or Strings allowing Expression in between them.
* The delimiter of a template literal is the backtick ``` character
* An expression inside the literal is enclosed in curly braces {} with a preceding dollar sign $

```javascript
function getDate(){
    const year = new Date().getFullYear();
    //return "The year is: " + year;    //This is ES5 format

    //Using ES6 format:
    return `This year is: ${year}`;
}

console.log(getDate());
```

## Thruthy & Falsy Values

* **Truthy:** Any value that is non-falsy is a truthy value
* **Falsy:** Falsy values includes: 0, Empty strings like " " or ' ', null (means there is no value at all), undefined (means no value assigned to a declared variable), NaN (Not a Number)

## Short-circuit evaluation

```javascript
let signInName = username || 'Guest';
```
In above example || statements check the left-hand condition first, so the variable signInName will be assigned the value of username if is truthy (or available), and it will be assigned the value of 'Guest' if the username is falsy. This concept is known as short-circuit evaluation.

## Ternary Operator:

```javascript
let isPass = true;

isPass? console.log('You Passed the exam!') : console.log('oh, you failed. Try Again!');
```

## Functions:

```javascript
function getStatus(){
  console.log('Passed!');
}

getStatus();  //output: Passed!
```

```javascript
function getStatus(name){
  console.log(name + ', You have Passed!');
}

getStatus('Ambreen');  //output: Ambreen, You have Passed!
```

## Additional Notes: 

https://softwaretestingtrends.com/es6-quick-reference/


