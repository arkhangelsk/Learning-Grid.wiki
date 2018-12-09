## How to create a class:

```javascript
class Employee {
  constructor(name, department) {
    this.name = name;
    this.department = department;
  }
}

const emp1 = new Employee('Tom', 'IT');
console.log(emp1.name);
```
**output:**
```
"Tom"
```
