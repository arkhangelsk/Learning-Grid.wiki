## Getters:

```javascript
const employee = {
  _name: 'Tom',
  _yearOfExp: 20,
  _dept: 'CS',
  get yearOfExp(){
    
    if((typeof this._yearOfExp) === 'number'){
      return `employee current year of experience is ${this._yearOfExp}`;
    } else {
      return 'Error: cannot retrieve value';
    }
  }
};

console.log(employee.yearOfExp);

```

**output:**
```
"employee current year of experience is 20"
```

## Setters:

```javascript
const employee = {
  _name: 'Ambreen',
  _yearOfExp: 20,
  _dept: 'CS',
 
  
  set yearOfExp(num){
  if((typeof num) === 'number'){
      this._yearOfExp = num;
      return `employee current year of experience is ${this._yearOfExp}`;
    } else {
      return 'Error: cannot set value';
    }
}
   
  
};

employee.yearOfExp = 25

console.log(employee._yearOfExp);

```

**output:**
```
25
```

## Factory Functions:

```javascript
const empFactory = (name, department) => {
  return {
    name: name,
    department: department,
    task() {
      console.log('Manufacturing');
    }
    
  }
};

const emp1 = empFactory('John', 'Finance');

emp1.task();

```

**output:**
```
"Manufacturing"
```

We can re-write above code by using the destructuring technique that was introduced in ES6 and is also known as property value shorthand:

```javascript
const empFactory = (name, department) => {
  return {
    name,
    department,
    task() {
      console.log('Manufacturing');
    }
    
  }
};

const emp1 = empFactory('John', 'Finance');

emp1.task();

```

## Destructured Assignment:

