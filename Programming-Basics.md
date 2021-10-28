The programming basics module is designed to train the participants to approach various logical problems and develop problem solving skills and tools, as well as teach them the basics of programming and debugging from the ground up. By the end of this module a participant should be able to:

- Identify common logical problem patterns and solve them by writing algorithms.
- Create small problem specific programs in JavaScript.
- Understand intermediate programming concepts such as recursive functions, closures, arrays, objects and classes.
- Identify and debug compilation, runtime and logical errors in JavaScript.

# Table of Content

- [Language](#language)
- [Functions I](#functions-i)
- [Data Structure](#data-structure)
- [Functions II](#functions-ii)
- [Classes](#classes)

## Language

### String Methods

In JavaScript when we create a string, we can start using the built-in methods of the object `String`, such as finding the length of a text string, joining, splinting and many more.

#### Length of the String

One of the simplest method is to know how big a piece of text is. 

```js
let str = "Hello!"
str.length; // returns 5
```

In the above example, the variable `str` is of type string and contains 5 characters. In a way, strings are similar to array, or strings are a "collection of characters".

#### Retrieving char from index

To get a specific character from a string we use the **square bracket notation**, similar to the array, and pass the index of the char.

```js
str[0]; // returns "H"

str[str.length - 1] // returns "o" -> the last index.
```

We could also do the reverse and search for a char in the text, and get the index as a return.

```
str.indexOf("e") // returns 1
```

The above code searches for the char "e" inside the world "hello" and returns the index of the first occurrence, in this case 1.  

To remove a substring from a text, the method `slice` is very useful. It accepts two arguments, the starting index and optional end index.

```js
str.slice(2) // returns "llo!"

str.slice(1, 3) // returns "el" from 1 up to, but not included, 3
```

#### changing case

Two methods for changing case is `toLowerCae()` and `toUpperCase()`. Useful to normalize user input to store a in a database.

```js
str.toLowerCase() // returns "hello!"
str.toUpperCase() // returns "HELLO!"
```

#### Updating parts of a string

To replace part a string to something else with `replace()` method can be very powerful and complex using regular expression. For now a simple example is just by using a substring like so:

```js
str.replace("!", "?") // returns "Hello?"
```

The code above finds the first occurrence of the char "!" and replaces with the "?". 

For the full list of Strings methods check the mozilla documentation.

- [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
- [26 strings methods](https://betterprogramming.pub/26-string-methods-in-javascript-6957500cf03f)

#### Regular Expression

RegExp are pattern used to match pattern in strings. It is not just a feature of JS, but used in many different place. It can be simple char like /abc/ or with special char /ab*c/. 

Js strings methods that use RegExp:

- exec()
- test()
- match()
- matchAll()
- replace()
- replaceAll()
- search()
- split()

Creating an RegExp can e either literal or calling the constructor of [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)

```js
// literal
let re = /abc/;

// Using the constructor
let re = new RegExp('abc');
```

##### Assertions

Assertions include boundaries, which indicate the beginnings and endings of lines and words, and other patterns indicating in some way that a  match is possible (including look-ahead, look-behind, and conditional  expressions).

- ^  -->  Match the beginning of input  / ^A/ eg Anna. 
- $ --> match end of input /t$/ eg. eat
- \b --> word boundary, such as between a letter and spaces.
- \B --> non word boundary.

##### Character classes

Used to tell difference of chars, such as, letters and digits.

- .  --> Matches any single character *except* line terminators
-  \d  --> any digit 0-9   /\d/ or /[0-9]/
- \D  --> any non digit char  /\D/ or /[ ^0-9]/
- \w --> any alphanumerical char including underscore equivalent to / [A-Za-z0-9_] /
- \W --> any non alphanumerical equivalent [ ^A-Za-z0-9_]
- \s and \S --> match white space and non white space

##### Groups and ranges

- x|y --> matches 'x' or 'y' eg /apples|oranges/
- [ a - z ] --> matches a range from a to z lowercase
- [ ^a - z ] --> does not matches a range from a to z lowercase
- ( foo ) --> Matches 'foo' and remembers the match.


## Functions I

### The call Stack

### Defining a Function

Functions in JS are declared, or defined with the keyword `function` followed by the name of the function. The name convention follow the same rules of variables. After the name follow a set of parenthesis, which are used to pass option parameter. The code body, or block is contained inside a set of curly brackets.

```jsx
//function declaration
function functionName(/* arguments does here*/) {
	//BODY 
	// Code to run is written here

	// option a return value, void if omitted
	return "someValue"
}

//void function (doesn't have a return value.
function sayHello() {
	console.log("Hello, World!");
}

//Calling the function
sayHello()
```

Now we have a `sayHello()` function that we can call it as many time as needed.

### Function Parameters

In the example above, the *sayHello()* function does not take any parameter or values to be used inside the function body. We can pass the arguments inside of the parenthesis.

```jsx
function sayHello(name) {
	console.log(`Hello, ${name}!`)
}

sayHello("Martin") // print: "Hello, Martin!"
```

### Returning Values

Functions can be *void*, or have a return value. The `return` keyword is used once and in the last place inside the function body. Once the function is called, the value can be stored in a variable, log to the console or used elsewhere.

```jsx
// return of type interger
function sum(x, y) {
	return x + y
}

const result = sum(3, 5) 

console.log(result) // 8
```

### Function Expression

As we can store the value of the function in a variable, we can also pass the whole function and into an value like so: 

```jsx
const sum = function (x, y) {
	return x + y;
}
sum(100, 3) 
```

### Arrow Function

As of 2016, there is a new and shorter way to use functions with a fat arrow `=>` instead of the keyword `function`.

```jsx
//Parenthesis must be include if no value or more than one
const multiply = (x, y) => {
	return x * y;
}

// parenthesis may be ommited with single value
const square = x => {
	return x * x
}

//When writing a single line function without curly brackets, the return values
// is implicite
const square = x => x * x

```

### Resources

- [understanding basics](https://codeburst.io/javascript-functions-understanding-the-basics-207dbf42ed99)
- [Eloquent Functions](https://eloquentjavascript.net/03_functions.html)
- [Basics Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/return)

Articles

- [JSTutorial](https://www.javascripttutorial.net/javascript-return-multiple-values/)
- [Explaining functions](https://medium.com/swlh/introduction-to-javascript-basics-cf901c05ca47)
- [Complete guide](https://js.plainenglish.io/javascript-basics-functions-44bee1c31846)

Video Tutorial

- [JSFunction](https://www.youtube.com/watch?v=R8SjM4DKK80)
- [JSFunction](https://www.youtube.com/watch?v=fYbhD_KMCOg)
- [JSFunction](https://www.youtube.com/watch?v=N8ap4k_1QEQ)

## Data Structure

## Functions II

### Asynchronous Programming

Some functions takes time to complete, think of an API request, but it would be impractical to sit and wait for the program to finish this task so it can continue using other parts of the program. Async model allows multiple things to happens at the same time. Js cleverly places some tasks in a queue and executes the code when is ready. 

One way to deal with async is to pass a second argument to a function as a *callback*. A classic example is the setTimeout() function that takes a number in milliseconds as second argument. When the time is up, the code passed as the first argument runs.

```js
/* The word "Tick" will be prited to the cosole every 
*  1 second.
*/
setTimeout(()=> console.log("Tick"), 1000)
```

#### Callback

In the DOM, event listener are also trigger when a condition is meet. For example when the user click a button. 

```js
<button id="btn">Click me</button>

document.queryselector("#btn")
    .addEventListener("click", function() {    
      console.log("The button was clicked");
});

const sum = (num1,num2) => {
   return num1+num2
}
const mult = (num1,num2) => {
   return num1*num2
}
const calculate = (num1,num2,op){ 
       return op(num1,num2);
 }
const result1 = calculate(5,6,sum);
const result2 = calculate(2,3,mult)
console.log(result1); // 11
console.log(result2); // 6
```

Another scenario is when we make request to the database, or an API from the Internet. The response can takes some time. 

```js
const getUserFromAPI(callback) => {
    // request that takes time to return
    callback()
}

const getId= () =>{
    console.log("Id ready to use");
}

getUserFromAPI(getId);
```

#### Promise

A *Promise* is an object representing the eventual completion or failure of an asynchronous operation. Most people are consumers of already-created promises.

Essentially, a promise is a returned object to which you attach callbacks, instead of passing callbacks into a function.

A *Promise* is one of these three states:

- *pending*: initial state, neither fulfilled nor rejected.
- *fulfilled*: the operation was successful.
- *rejected*: the operation failed.

```js
const myPromise = new Promise((resolve, reject) => {
  // do thing, then…

  if (/* everything worked */) {
    resolve("See, it worked!");
  }
  else {
    reject(Error("It broke"));
  }
});
```

To consume the returning value of a promise, we need to use `then` or `catch`, some rare occasion also `finally`.

```js
myPromise()
    .then(
	// code to run if everything is ok
	 ).catch(
	// code to run if error occors.
	 )
```



#### Resources

- [MDN](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)
- [freeCodeCamp](https://www.freecodecamp.org/news/javascript-callback-functions-what-are-callbacks-in-js-and-how-to-use-them/)
- [callback video](https://www.youtube.com/watch?v=Nau-iEEgEoM)
- [Promise video](https://www.youtube.com/watch?v=DHvZLI7Db8E)
- [eloquent async](https://eloquentjavascript.net/11_async.html)

## Classes

### Objectives

By the end of this sub module, learners should be able to:
- Understand scope and state in relation to objects and explain the `this` and `new` keywords in that context
- Declare and write classes in JavaScript to produce objects of the same structure
- Compare between a static class and an instance in JavaScript
- Understand basic algorithm complexity and its relation to data structures


#### Resources

|Resources      |      Internal	    |       External  	|       Articles  	|       Video Tutorial  	|
|---	        |---	            |---		        |---		        |---		        |
|1  	       	|   	            |[MDN JS Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)   	        	|[Complete Guide to JS Classes](https://dmitripavlutin.com/javascript-classes-complete-guide/  )               |[JS Classes Tutorial](https://www.youtube.com/watch?v=bq_jZY6Skto)                   |
|2  	       	| 	            |[javascript Tutorial](https://www.javascripttutorial.net/es6/javascript-class/)   	        	|[Classes Prototype](https://www.digitalocean.com/community/tutorials/understanding-classes-in-javascript)               |[JS Classes Tutorial](https://www.youtube.com/watch?v=Ug4ChzopcE4)                   |
|3 	       	| 	            |[JS Classes](https://www.samanthaming.com/tidbits/39-es6-classes/)   	        	|[Classes v8.dev](https://v8.dev/features/class-fields)               |[JS Classes Tutorial](https://www.youtube.com/watch?v=XoQKXDWbL1M)                   |
|4 	       	| 	            |[JS Classes](https://www.mediaevent.de/javascript/class.html)   	        	|[Private field in Classes](https://www.sitepoint.com/javascript-private-class-fields/)               |[JS Classes Tutorial](https://www.youtube.com/watch?v=E64jLjKci8Y)                   |



### Definition

Classes are a template for creating objects. It is often analogous to a blueprint to build a house. In this case with one blueprint you can construct many houses.

Classes in JavaScript are 'syntactic sugar' for prototype inheritance [mdn Inheritance](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance) already used prior to ES2015.  Every object is js has a hidden property called `Prototype`, you can see that in the console of Firefox. 

In order to create a class we use the keyword `class`

```js
// class declaration
class User {
    // the body of a class
};

// class expression
const User = class {
    // the body of the class
};
```

The class object is useful when creating an instance of it and using the methods attached to it. We already used class for example with the `Date()` object and instantiated with the `new` keyword.

```js
//instance = new Class()

const myUser = new User();
// new User() creates an instance of the User class.
```

 Our User class needs some properties and methods that we want to use and inherit. We needs first to *construct* those properties with the keyword `constructor()`

```js
// constructor(prop1, prop2,...)

class Player {
    constructor(name, level) {
        this.name = name;
        this.level = level;
    }
}

// instatiate a new Player with a name and a level. 
const jane = new User('Jane', 24) 
```

Read more about the keyword `this` here: [mdn this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this). In short, it refer to the object itself. 



















