# Data Structure

## Overview

Just as natural languages are meant to convey and manipulate ideas, most often programming languages must convey and change data. The Data Structure sub module provides learners with tools to structure, iterate, and change data with JavaScript.

### Objectives

By the end of this sub module, learners should be able to:

- Compare between primitive and referential Data Types in terms of their relation to the computer’s memory
- Create, access, manipulate and convert between arrays and objects in JavaScript
- Use higher order array methods in order to manipulate arrays in JavaScript

### Table of content

- [Objects](#objects)



### Objects

The Object class represents a data type of JavaScript. It is used to store key values pairs collection. Nearly all objects in Js are instance of **Object** and therefore inherits many interesting properties and methods we can use [1][mdn objects].



#### Creating an object

There are two ways to create an object.  Assigning with the `{}` curly brackets or with the `new` keyword. 

```js
// Initialize an empty object literal
const literalObj = {};

// Initialize with the new keyword
const constructorObj = new Object();
```

Empty objects are not terrible useful, and it is most common to see containing already some data.

```js
const bunny ={
    //key: value
    name: "bug bunny",
    "animal member": "rabbit",
    isReal: false,
    greed: function() {
        return `Hey, whatsap doc, my name is ${this.name}`
        // the 'this' keyword refer to the object itself.
    } 
}
```

#### Retrieving data from object

The two ways to access an object's property are: 

- the dot notation `.`
- The bracket notation `[]`

The fastest way is to use the dot nation, but somethings that won't be possible. We can get the bunny name like so `bunny.name` however the dot notation won't with `"animal member"` as it was declared with double quotation. For that we use `bunny["animal member"]`. The square notation is also common to using when retrieving data through an iteration as in `for ... in` .

#### Adding and modifying values

we can use the assignment operator `=` to create new key value properties, or to modify existing ones.

```js
//adding new properties
bunny.age = 12;

//modify existing ones
bunny.isReal = true

// deleting values
delete bunny.greed() // returns true if property correctly removed
```

#### Iteration

The build in way to loop through the properties of an object is the `for ... in` loop. Don't confuse with the `for ... of` loops for arrays [2][array loop]

```js
for (let key in bunny) {
    console.log(`${key} : ${bunny[key]}`)
}
```

Another built in way to create an array of the keys is with `Object.keys(bunny)` and for the values with `Object.values(bunny)`. 



#### Destructuring

The **destructuring assignment** syntax is a JavaScript expression that makes it possible to unpack values from arrays, or properties from objects, into distinct variables.

This assignment works both for objects and array. [mdn reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment). 

- Array Destructuring

```js
/* Array Destructuring */
const [firstElement, secondElement] = list;
// is equivalent to:
// const firstElement = list[0];
// const secondElement = list[1];

/* 
*  Array index 0 alloated to a
*  index 1 allocated to b
*  remaining values allocated to rest
*/
let = [a, b, ...rest] = [10, 20, 30, 40, 50];

console.log(a) // returns 10
console.log(b) // returns 20
console.log(rest) // returns an array [30, 40, 50]
```

- Object Destructuring

```js
/* Object Destructuring */
const {key_a, key_b} = myObject;
// is equivalent to:
// const key_a = myObject.key_a;
// const key_b = myObject.key_b;

const user = {
    name: "John",
    age: 30,
    isLoggedIn: true
}
const { name, age, isLoggedIn } = user;
console.log(name) // returns "John"
console.log(age) // returns 30
console.log(isLoggedIn) // returns true

let {a, b, ...rest} = {a: 10, b: 20, c: 30, d: 40}
a; // 10
b; // 20
rest; // { c: 30, d: 40 }
```

**Combining values** of two different objects into one we could use the built in method `assign()` or we could use the newer shorter syntax with the spread operator `...` [mdn spread](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)

```js
// Object.assign(target, ...sources)
const target = {name: "John", age: 30};
const source = {last: "Smith", married: true};

const combined = Object.assign(target, source);
console.log(combined) // {name: "John", age: 30, last: "Smith", married: true}
/*
* warning, in the above example, 'target' was also modified
*/

/*Merging Objects*/
const o1 = { a: 1 };
const o2 = { b: 2 };
const o3 = { c: 3 };

const obj = Object.assign(o1, o2, o3);
console.log(obj); // { a: 1, b: 2, c: 3 }
console.log(o1);  // { a: 1, b: 2, c: 3 }, target object itself is changed.

/* Using the spread operator */
let obj1 = { foo: 'bar', x: 42 };
let obj2 = { foo: 'baz', y: 13 };

let clonedObj = { ...obj1 };
// Object { foo: "bar", x: 42 }

let mergedObj = { ...obj1, ...obj2 };
// Object { foo: "baz", x: 42, y: 13 }

```



Reference: 

[mdn objects]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object	"mdn objects"

[array loop]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of	"Array loop"



 #### Resources

- [Working with objects](https://www.digitalocean.com/community/tutorials/how-to-use-object-methods-in-javascript)

- [Object clone vs reference](https://javascript.info/object-copy#:~:text=One%20of%20the%20fundamental%20differences,%E2%80%9Cas%20a%20whole%20value%E2%80%9D.)

- [Higher Order Array Methods](https://dev.to/shrihankp/higher-order-array-methods-in-javascript-14e7)
- [Array methods destructuring](https://javascript.info/destructuring-assignment )

Articles

- [Objects Methods](https://medium.com/youstart-labs/javascript-object-methods-every-developer-should-know-c68c132a658)
- [Deep cloning vs reference](https://medium.com/irrelevant-code/javascript-deep-cloning-and-value-vs-reference-5bf09bf980d6)
- [A list of Js Array methods](https://medium.com/@mandeepkaur1/a-list-of-javascript-array-methods-145d09dd19a0)

Video Tutorial

- [Objects Methods](https://www.youtube.com/watch?v=VmicKaGcs5g)
- [Clone vs reference](https://www.youtube.com/watch?v=-hBJz2PPIVE)
