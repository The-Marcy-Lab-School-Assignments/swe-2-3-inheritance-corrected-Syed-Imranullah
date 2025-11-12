# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1

Inheritance in object-oriented programming allows one class to use the properties and methods of another class. It helps developers avoid repeating code and makes programs easier to organize and maintain. Without inheritance, you would have to rewrite the same methods in multiple classes, which would make your code harder to manage and more likely to errors.

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() { return "eating"; }
}

class Dog extends Animal {
  bark() { return "woof"; }
}

class Puppy extends Dog {
  play() { return "playing"; }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 2

When rex.eat() is called, JavaScript first looks for the eat() method in the Puppy class. Since it doesn’t exist there, it moves up the prototype chain to the Dog class, and then to Animal, where it finds eat(). This works because inheritance connects these classes through prototypes, allowing rex (a Puppy instance) to access methods defined in its parent and parent classes.

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    super(name, salary);
    this.department = department;
  }

  getDetails() {
    return `${super.getDetails()} and manages the ${this.department} department.`;
  }
}

```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3
The super keyword in the constructor calls the parent Employee constructor so the name and salary properties are set up correctly. In getDetails(), super lets the subclass use the parent’s method instead of rewriting it. Without super, the subclass wouldn’t have access to the parent’s properties or methods properly, which could cause errors or missing information.