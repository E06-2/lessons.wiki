# Data Structure

## Overview

Just as natural languages are meant to convey and manipulate ideas, most often programming languages must convey and change data. The Data Structure sub module provides learners with tools to structure, iterate, and change data with JavaScript.

### Objectives

By the end of this sub module, learners should be able to:

- Compare between primitive and referential Data Types in terms of their relation to the computer’s memory
- Create, access, manipulate and convert between arrays and objects in JavaScript
- Use higher order array methods in order to manipulate arrays in JavaScript

### Table of content

- [Array](#array)
- [Objects](#objects)

### Array

Working with data set, Js provides an *list-like object* called **Array**. The content and length of an array is not fixed. We can modify create methods and function to work with it or use the many methods already given to us. [Array mdn](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).

Items of the array cannot be indexed with strings, we must use integers. So each member of the array is associated with an index starting from *zero*. 

```js
// Creating an Array.
let fruits = ["Banana", "Apple", "Orange"];

// Access an item with the index position
let first = fruits[0]; // asign "Banana" to the variable first.

//Loop over an array for_of
for (let fruit of fruits){
    console.log(fruit) 
}
// Loop over DOM collection
const articleParagraphs = document.querySelectorAll('article > p');

for (const paragraph of articleParagraphs) {
  paragraph.classList.add('read');
}

//Loop over with forEach()
fruits.forEach(function(item, index, array) {
  console.log(item, index)
})
// Banana 0
// Apple 1
// Orange 2
```

#### Basic Array methods

The Class **Array** offers us a ton of method that an instance of array inherits. Some are for reading and other are for modifying it.

```js
// Reading the length of the array
let length = fruits.length // 3

// Adding item to the end with push()
fruits.push("Pear") // ["Banana", "Apple", "Orange", "Pear"]

// Removing item from the end with pop()
fruits.pop() // ["Banana", "Apple", "Orange"]

// Adding item to the beginning with unshift()
fruits.unshift("Pear") // ["Pear", "Banana", "Apple", "Orange"]

// Removing item from the beginning with shift()
fruits.unshift() // ["Banana", "Apple", "Orange"]

//Finding the index of an Item with indexOf()
let pos = fruits.indexOf('Apple') // 1

//Remove an item by index position
let removedItem = fruits.splice(pos, 1) // ["Banana", "Orange"];

//copy an Array with slice()
let shallowCopy = fruits.slice(); 
```

#### Advanced methods

More complexes methods are slowly being introduced to language, you are obviously free to create your own, or use the ones already provided.

```js
const numbers = [1, 2, 3, 4, 5, 6];

// Filter an array based on condition
//filter((element, index, array) => { ... } )
let evenNumbers = numbers.filter((num) => num % 2 === 0 );

// The sum of items with reduce()
//reduce((previousValue, currentValue, currentIndex, array) => { ... }, initialValue)
let sum = numbers.reduce((prev, curr) => prev + curr, 0)

//sorting an array with sort()
//sort((firstEl, secondEl) => { ... } )
let reversed = numbers.sort((a, b) => a - b)

//loop over each item returning a value 
// map((element, index, array) => { ... })
let double = numbers.map(x => x * 2)
// [2, 4, 6, 8, 10, 12]

//Since map builds a new array, using it when you aren't using the returned array is an anti-pattern; use forEach or for...of instead.


```

  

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
