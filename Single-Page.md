# Single Page Application



### Table of content

- [DOM](#document-object-model-dom)
- [Local Storage](#local-storage)

## Document Object Model (DOM)

###  Overview

The built in DOM apis in the browser is the first stepping stone in creating a truly dynamic experience. In this sub module, the learners will be acquainted with writing JavaScript for the browser environment, and use it to explore and manipulate the document structure. Making the web interactive, requires us to attach functionality and react to actions the user might perform on our page.

### Objectives

By the end of this sub module, learners should be able to:

- Add scripts to an HTML document
- Select, add, remove and manipulate elements from the DOM
- Add and remove event listeners to and from elements in the DOM
- Use common keyboard, mouse and form events to execute code
- Use event delegation techniques to optimize the user experience
- Identify resources for further information on the DOM api

### Resources

- Documentation
  1. [mdn intro](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)
  2. [bitsofco](https://bitsofco.de/what-exactly-is-the-dom/)
  3. [get element](https://javascript.info/searching-elements-dom)
  4. [get element](https://attacomsian.com/blog/getting-dom-elements-javascript)
  5. [mdn dom events](https://developer.mozilla.org/de/docs/Web/Events)
  6. [list of dom events](https://developer.mozilla.org/de/docs/Web/Events)
  7. [handling form](https://eloquentjavascript.net/2nd_edition/18_forms.html)
  8. [event bubbling](https://javascript.info/bubbling-and-capturing)
  9. [event delegation](https://dmitripavlutin.com/javascript-event-delegation/)
- Articles
  1. [freeCodeCamp why dom](https://www.freecodecamp.org/news/whats-the-document-object-model-and-why-you-should-know-how-to-use-it-1a2d0bc5429d/)
  2. [How to DOM](https://www.digitalocean.com/community/tutorials/how-to-access-elements-in-the-dom)
  3. [Understanding Events](https://timothyrobards.medium.com/javascript-fundamentals-understanding-events-4def8c47e313)
  4. [Form interaction](https://www.javascripttutorial.net/javascript-dom/javascript-form/)
  5. [Event bubble and capture](https://flaviocopes.com/javascript-event-bubbling-capturing/)
  6. [Event Delegation](https://programmingwithmosh.com/javascript/javascript-event-bubbling-and-event-delegation/)
- Video
  1. [Ninja DOM](https://www.youtube.com/watch?v=FIORjGvT0kk&list=PL4cUxeGkcC9gfoKa5la9dsdCNpuey2s-V)
  2. [Intro to DOM](https://www.youtube.com/watch?v=8-q21K0w2WE)
  3. [Event delegation](https://www.youtube.com/watch?v=pKzf80F3O0U&list=PLVvjrrRCBy2JS8__NYlhPeaoNz2p1aPEN&index=26)

### DOM and JavaScript

The DOM is not part of JavaScript, but instead belongs to the Web API. Js uses the DOM to to access the document and its elements. It can be accessed and manipulated with the programming language.

The DOM is often referred to as **DOM tree**, and consists of a tree of objects called **nodes**.

To start using and modifying the DOM, we have to first create an `<script>` inline or as a separate file.

```html
<!-- Not recommended to mix html structure with script-->
<body onload="console.log('Welcome to my home page!');">
    
 <!-- Better to add as a separate file-->
 <script src="./js/script.js"></script>
```

#### Accessing elements in the DOM

| Gets              | syntax | Method                   |
| ----------------- | ------ | ------------------------ |
| ID                | #title | getElementById()         |
| Class             | .nav   | getElementsByClassName() |
| Tag               | div    | getElementsByTagname()   |
| Selector (Single) |        | querrySelector()         |
| Selector (all)    |        | querrySelectorAll()      |



#### Event Handlers and Event Listeners

An *event handler* is a Js function that runs when an event fires. Common events are: **Mouse** (click, dbclick, mouseeneter, mouseleave), **Form** (submit, focus, blur) **Keyboard Events** (keydown, keypress) and many more. 

Event listeners watch for an event on an element, instead of assigning the event directly to a property on the element, we’ll use the `addEventListener()` method to listen for the event. It takes two parameters, the event to listen and the callback function.

```js
const btn = document.getElementById('#button');
btn.addEventListener('click', (event) => {
   // code to execute when button is clicked
   console.log("button was clicked: ", event)
});
```

**Event Objects** 

The `Event` object consists of properties and methods that all events can access. It is passed through a listener function as a parameter. It is typically written as `event` or `e`.  From here we can access a whole lot of information related to the element, for example the key pressed, the text inside. One of the most common is the target, `event.target`.

#### Bubbling - Event propagation

When an event happens on an element, it first runs the handlers on it, then on its parent, then all the way up on other ancestors.

If we have 3 nested elements `FORM > DIV > P` if we click on the `<p>` elements, this click function is the propagated up the hierarchy. 

```html
<form onclick="alert('form')">FORM
  <div onclick="alert('div')">DIV
    <p onclick="alert('p')">P</p>
  </div>
</form>
```

In the above example, clicking on the `form` will run only one function, however clicking on the `p` element will run all 3 functions (the event.target is still the `p`)

#### Event Delegation

We can leverage the concept of event bubble and propagation to write less code and make our web page more dynamic with *Event Delegation*. 

The idea of event delegation is simple. Instead of attaching the event listeners directly to the buttons, you *delegate* listening to the parent `<div id="buttons">`. When a button is clicked, the listener of the parent element catches the *bubbling event* (recall the event propagation?).

```html
<div id="buttons"> <!-- Step 1 -->
  <button class="buttonClass">Click me</button>
  <button class="buttonClass">Click me</button>
  <button class="buttonClass">Click me</button>
</div>
<script>
  document.getElementById('buttons')
    .addEventListener('click', event => { // Step 2
      if (event.target.className === 'buttonClass') { // Step 3
        console.log('Click!');
      }
    });
</script>
```

 Another approach to solve the above code would be to target all the `buttonClass` and add event listeners using a for loop. The problem would be if we later add new items with the same class, we would've also the need to attach a new event listener to it. 

## Local Storage

- Web storage objects `localStorage` and `sessionStorage` allow to save key/value pairs in the browser.
- `localStorage` data persist even after a browser restart. Wheres `sessionStorage` data only survive after a page refresh, but is lost if you close your browser.

Methods related to this object:

- `setItem(key, value)` – store key/value pair.
- `getItem(key)` – get the value by key.
- `removeItem(key)` – remove the key with its value.
- `clear()` – delete everything.
- `key(index)` – get the key on a given position.
- `length` – the number of stored items.

Object-like access

- //set key -> localStorage.test = 2
- // get key -> localStorage.test

**Strings only** : the key value pair must 

- The keys and the values stored with `localStorage` are *always* in the UTF-16 [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString) format, which uses two bytes per character. As with objects, integer keys are automatically converted to strings.

### Resources

- [complete guide](https://blog.logrocket.com/localstorage-javascript-complete-guide/)
- [localStorage mdn](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [Tania Guide](https://www.taniarascia.com/how-to-use-local-storage-with-javascript/)

