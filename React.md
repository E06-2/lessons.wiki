# React.js - Single Page Application

### Schedule and outcome (24.11.2021 - 10.02.2022 )

24.11 – 25.11 Week one

- Intro to React
- Create a React App
- Boilerplate
- First SPA

29.11 – 02.12 Week two

- Nested SPA
- Props
- React Tree structure, passing props

06.12 – 09.12 Week three

- Intro to state, React dev tools, useState
- State input
- Counter
- Toggle conditionals
- Conditional styling
- Function calls

13.12 – 16.12 Week four

- Inputs – forms, Drop down list, Radio buttons, checkboxes, multiple 
  checkboxes 

- useEffect – Once, on a state change, cleanup function

- useRef

20.12 – 21.12 Week five, short week before Christmas break

- Small project

03.01.2022 – 06.01 Week six

- Context API
- Refactor and or Project
- useReducer
- Context API and useReducer
- Refactor above project to use useReducer

10.01 – 13.01 Week seven

- Custom hooks
- Simple Todo App
- Project
- Intersection Observer, basic intro (A nice to know, not part of React)

17.01 – 20.01 Week eight

- Complex Todo App
- Project – use of context, custom hooks, useReducer

24.01 – 27.01 Week nine

- React Router Dom
- First Router
- Passing route parameters and state
- Route Navigation
- Conditional navigation
- Simple page authorization
- Ecommerce Project

31.01 – 03.02 Week ten

- Vercel deployment, Private Hosting deployment
- Final module SPA project

07.02 – 09.02 Week eleven

- Final module SPA project
- Presentations

## Boilerplate

What is single page application and why we need it

### Objectives

By the end of this sub module, learners should be able to:

- Define and explain the uses of a Single Page Application
- Explain the MVC acronym with emphasis on a Single Page Application as the View layer
- Understand key feature of React and at its ecosystem
- Use Create React App to quickly start a React application project
- Use React Dev Tools to inspect a simple React application

### Resources 

- [How React Works - fcc](https://www.freecodecamp.org/news/react-under-the-hood/)
- [What is JSX](https://reactjs.org/docs/introducing-jsx.html)

Articles

- [Key Concepts](https://levelup.gitconnected.com/new-to-react-you-need-to-understand-these-key-concepts-before-anything-else-2247efc1eaac)
- [Basic Use of JSX](https://medium.com/@latoyazamill/understanding-the-basics-of-using-jsx-with-react-7d5d78174d4b)
- [React Overview - Tania](https://www.taniarascia.com/getting-started-with-react/)

Videos

- [React Intro](https://www.youtube.com/watch?v=JPT3bFIwJYA)
- [JSX](https://www.youtube.com/watch?v=7fPXI_MnBOY)

## Framework
MVC Concepts: V is for View (Brief Definition).

The **Model View Controller** (MVC) design pattern specifies that application consist of a data model, presentation of the information and the control information.

We are now start working with React, and that fits our *View* in the MVC model.

![MVC Pattern](https://github.com/E06-2/lessons/blob/master/wiki_images/mvc.png)

As we can see from the image the code base is separated in different components. The view's job is to decide what the user will see on their screen, and how. And here is where we use the `getElements` and `createElements` are used. Fetching data is the job for the controller. 

The most attractive concept of the MVC pattern is separation of concerns.

Modern web applications are very complex, and making a change can sometimes be a big headache.

## React starting point

To create a new project we can use the short cut provided with the *create react*:

```shell
# create a new app inside the folder 'my-app'
npx create-react-app my-app
```

The above command uses a whole bunch of code that we don't need and therefore will need to clean up. The next one is a cleaner boiler starting point from Joe.

```shell
# boiler plate version from joey
mkdir my-app
cd my-app
npx create-react-app . --template joey 
```

In the second example the project folder was created before calling the command.

Once with the project created, to run the server we need to open the terminal run the command `npm start`. To kill the running server use `ctr-c`; that is - control followed by c. 

React runs a server *usually* on port 3000. On your browser navigate to `http://localhost:3000/`. 

## JSX

The concept of JavaScript mixed with HTML (in our case the 'X', stands for XML) is the *language* of React. It is also just a syntactic sugar for creating specific JavaScript objects. Read more [here](https://reactjs.org/docs/introducing-jsx.html).

When we write:

```jsx
const title = <h1>Hello World</h1>
```

is the same as: 

```jsx
const tag = React.createElement("h1", {}, "Hello World")
```

Clearly our browser cannot read or understand something other than Js, for that the create react command includes a library called **babel** in its dependences that translate the code to a more browser friendlier way [link to babel](https://babeljs.io/).

What is great about the jsx, is that we can easily embed Js with html and create dynamic content, keeping our project smaller and more organized. 

To use js with the curly bracket `{}`. Anything you pass inside is valid js.

```jsx
// using varibles 
const userName = 'John Doe'
const element = <h1>My name is: {userName}</h1>
      
//Using functions
const formatName = (user) => user.name + " " + user.last
const element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);
```

## Components and Props 

It what makes it possible to break down the code base in smaller and independent  UI, that can be reused. 

Components are like JavaScript functions that accept arguments, called **props** in React, and return React elements.

```jsx
/**
* Passing variable down to child components
*/
const App () => {
    const name = "Jane"
    return <Header data={name}/>
}

/**
* props, short for property can be received in this way
*/
const Header = (props) => {
    return <h1>Hello, {props.name}</h1>
}
```

For more information on components and props, check the:

- [react doc](https://reactjs.org/docs/components-and-props.html#gatsby-focus-wrapper).
- [Understanding React Components](https://medium.com/the-andela-way/understanding-react-components-37f841c1f3bb)
- [video](https://www.youtube.com/watch?v=Y2hgEGPzTZY)

## State

We will be using the newer version of react for handling state management in function components called hooks.

Previously, in class components, you would use the state object and have to be careful with the lifecycle of your application.

- [State and Lifecycle](https://reactjs.org/docs/state-and-lifecycle.html)
- [lifecycle diagram](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)

You would need to worry about React functions that deal with rendering data `componentDidMount()` and freeing up resource with `componentWillUnmount()`. 

In order to use the state without writing a class component, React introduced Hooks that you need to import.  

```jsx
/* import useState hook from React*/
import React, { useState } from 'react';

const Count = () => {
    /*
    * useState gives us an Array with two values.
    * 0 index is the initial state (here set to 0)
    * 1 index is a function that update the state
    */
    const [count, setCount] = useState(0);
    
    /* This function handles a click event.
    * every time the button is clicked, it passes
    * to setCount a new value for the count
    */
    const handleClick = () => setCount(count + 1);

    return (
    	<div>
        	<p>Clicked: {count} times</p>
            <button onClick={handleClick}>Click me</button>
        </div>
    )
} 
```

The above example is the State Hook. Check out the react doc for more information. [Quick recap](https://reactjs.org/docs/hooks-state.html#recap)

- [hooks overview](https://reactjs.org/docs/hooks-overview.html)
- [useState hook](https://reactjs.org/docs/hooks-state.html)
- [faq use state](https://reactjs.org/docs/faq-state.html)
- [set state](https://reactjs.org/docs/react-component.html#setstate)

### Conditional Rendering

Conditional rendering works the same way as in with JavaScript. There is an
option to use the if-else operator in functions or the inline ternary operator 
in the return statement.

```jsx
const UserGreet (props) => {
    return <h1>Welcome back</h1>

const GuestGreet (props) => {
    return <h1>Please sign up</h1>
}

function Greeting(props) {
  const isLoggedIn = props.isLoggedIn;
  if (isLoggedIn) {
    return <UserGreet />;
  }
  return <GuestGreet />;
}
```
The code above renders a different component depending on the state of the value
of `isLoggedIn`.

And below is an example how you can use an inline code with Jsx

```jsx
const Toggle = () => {
  const [toggle, setToggle] = useState(true);

  return (
    <div>
      {toggle && <h1>This is some text</h1>}
      <button onClick={() => setToggle(!toggle)}>
        {toggle ? 'hide' : 'show'}
      </button>
    </div>
  );
};
```
The toggle works because in Js, `true && expression` evaluate to `expression`, 
and `fasle && expression` always evaluates to `false`.

- [react doc](https://reactjs.org/docs/conditional-rendering.html) ...

## useEffect

```jsx
useEffect(callback[, dependencies]);
```

- `callback` is the function containing the side-effect logic. `callback` is executed right after changes were being pushed to DOM.
- `dependencies` is an optional array of dependencies. `useEffect()` executes `callback` only if the dependencies have changed between renderings.

In react class components the  method used to perform side effects is the `componentDidMount` and `componentDidUpdate`. Not with function components! Here a more simpler approach is sued with the hook `useEffect`.

```jsx
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Similar to componentDidMount and componentDidUpdate:
  useEffect(() => {
    // Update the document title using the browser API
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

Side effects are manually changing the DOM, data fetching as an example. There two common kinds of side effect; **those that don't require cleanup, and those that do**.

### Effects Without Cleanup

The example above every time the user click the button, it cause the component to re-render. The useEffect function is being called every time there is a render in order to get the latest state. 

### Effects with Cleanup

Cleanup function are used to prevent memory leak and make the application more effectively. We use a return keyword and use a function that clean the the running process.  An API call, or a setInterval.

```jsx
useEffect(() => {
  // Side-effect...
  return function cleanup() {
    // Side-effect cleanup...
  };
}, dependencies);
```

### Dependencies argument

The argument dependencies of `useEffect(callback, dependencies)` lets you control the behavior of the function.

- Not provided - runs after every rendering

  ```jsx
  useEffect(() => {
      // Runs after EVERY rendering
    });  
  ```

- Empty array [ ] - runs only once after the initial rendering

  ```jsx
  useEffect(() => {
      // Runs ONCE
    }, []);  
  ```
  
- With Dependencies - side effect run when dependencies values changes
  
  ```jsx
  function MyComponent({ prop }) {
    const [state, setState] = useState('');
    useEffect(() => {
      // Runs ONCE after initial rendering
      // and after every rendering ONLY IF `prop` or `state` changes
    }, [prop, state]);
  }
  ```
  
### useEffect resources

- [Simpler explanation](https://dmitripavlutin.com/react-useeffect-explanation/)
- [React doc](https://reactjs.org/docs/hooks-effect.html)
- [How to example](https://www.digitalocean.com/community/tutorials/how-to-call-web-apis-with-the-useeffect-hook-in-react)
- [video](https://www.youtube.com/watch?v=0ZJgIjIuY7U)

## useRef

```jsx
const refContainer = useRef(initialValue);

//access the ref value
const value = refContainer.current;

//update the reference value
refContaier.current = newValue;
```

This built-in hook accepts one argument as the initial value and returns a **mutable** reference (ref) object. The returned object has an important property called `.current` whose value is initialized with the passed argument.  

There are a few good use cases for refs:

- Managing focus, text selection, or media playback.
- Triggering imperative animations.
- Integrating with third-party DOM libraries (e.g. Canvas).

Two things to remember about `useRef`:

1. The value is *persisted* between re-rendering
2. Updating *does not trigger* a re-rendering

Read more:

- [useRef](https://reactjs.org/docs/hooks-reference.html#useref)
- [Refs and the DOM](https://reactjs.org/docs/refs-and-the-dom.html)
- [useRef guide](https://dmitripavlutin.com/react-useref-guide/)

## useReducer

If your app is small, state management is easier done with the hook `useState`. This hook is just a rewrite (syntactic sugar ) for another hook `useReducer`. 

As your project start to increase in size and complexities, it is a good idea to separate some logic. The component deals only with rendering data, and state logic is dealt elsewhere.

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

The `useReducer` accepts two arguments. The first `reducer` is of type `(state, action) => newState`, and the second is the initial state. The return array contain 2 items, *current state* and *dispatch function*.

 In order to change the state, we have to use the second argument from the array `dispatch`.

The initial state `initialState` can be initialized in-line or as a separate constant. 

```jsx
const initialState = {count: 0};
```

The `dispatch` method accepts an **action** object that can be sent to the `reducer`. This objects describes how to update the state.

```jsx
// without payload
const action = {
  type: 'increment'
};

//with payload
const action = {
  type: 'add',
  user: { 
    name: 'John Smith',
    email: 'jsmith@mail.com'
  }
};

dispatch(action)
```

The `reducer` accepts two parameters: the *current state* and an `action object`. It returns then a **new state**. 

```jsx
function reducer(state, action) {
  let newState
  switch (action.type) {
    case 'increment':
      newState = {count: state.count + 1};
    case 'decrement':
      newState = {count: state.count - 1};
    default:
      throw new Error();
  }
  return newState;
}
```

How it all comes together

![UseReducer](https://github.com/E06-2/lessons/blob/master/wiki_images/useReducer.png)

- Event Handles calls the dispatch with the action object
- Action object is redirect to the reducer
- Reducer uses the action to update state (returns a new state)
- React checks if the state was changed and if yes, it re-renders the component.

This is a rewrite of the counter function from earlier [link](https://github.com/E06-2/lessons/wiki/React#state). 

```jsx
const initialState = {count: 0};

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return {count: state.count + 1};
    case 'decrement':
      return {count: state.count - 1};
    default:
      throw new Error();
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <>
      Count: {state.count}
      <button onClick={() => dispatch({type: 'decrement'})}>-</button>
      <button onClick={() => dispatch({type: 'increment'})}>+</button>
    </>
  );
}
```

Resource:

- [React doc](https://reactjs.org/docs/hooks-reference.html#usereducer)
- [Easy guide](https://dmitripavlutin.com/react-usereducer/)
- [video intro](https://www.youtube.com/watch?v=kK_Wqx3RnHk)

## Portals

Portals provide a first-class way to render children into a DOM node that exists outside the DOM hierarchy of the parent component.

```jsx
ReactDOM.createPortal(child, container)
```

The first argument `child` is a react renderable element, the second is a container DOM element. 

### Usage

```jsx
//index.html
<html>
  <body>
    <div id="root"></div>
    <div id="modal"></div>
  </body>
</html>

// modal.jsx
const Modal =() => {
    return createPortal(<Child />, document.querySelector('#modal'))
}
```

The entry point for the app is the `#root` element. The modal is set apart as a sibling element on the DOM, but it behaves as a normal React child element from root, that includes event bubbling.

## Children in JSX

In JSX expressions that contain both an opening tag and a closing tag, the content between those tags is passed as a special prop: `props.children`. There are several different ways to pass children:

```jsx
// String Literals
<MyComponent>Hello world!</MyComponent>

//JSX Children
<MyContainer>
  <MyFirstComponent />
  <MySecondComponent />
</MyContainer>


const Sidebar = (props) => {

    return (
        <div className="sidebar">
            {props.children}
        </div>
    )
}

<Sidebar>
    <nav>
        <a href="#">Home</a>
        <a href="#">Posts</a>
        <a href="#">Contact</a>
    </nav>
</Sidebar>
```

## Context API

Context provides a way to pass data through the component tree without having to pass props down manually at every level. Avoids **prop drilling**.

Using the context in React requires 3 simple steps: *creating* the context, *providing* the context, and *consuming* the context.

```jsx
const MyContext = React.createContext(defaultValue);
```

`React.createContext` creates a context object that allows a component to subscribe to it. This gives access to the values (what's in store) from the closest matching `Provider`. The value argument passed is generally undefined. For other use cases for `defaultValue` read the documentation. 

```jsx
<MyContext.Provider value={/* some value */}>
```

Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes.

Descendants from this provider have access to the values passed by the `value` property. 

```jsx
// current value from MyContext
const value = useContext(MyContext);
// values to be used in a component
const { data, loading, error } = value;
```

Accepts a context object (the value returned from `React.createContext`) and returns the current context value for that context. The current context value is determined by the `value` prop of the nearest `<MyContext.Provider>` above the calling component in the tree.

An oversimplification of an App that uses the context API.

```jsx
import { useContext, createContext } from 'react';
// step 1 create cotext
const UserContext = createContext(undefined);

const App = () => {
    const userName = "John Smith";
  return (
      {/*Step 2 providing the context*/}
    <UserContext.Provider value={userName}>
      <UserInfo />
    </UserContext.Provider>
  );
}

const UserInfo = () => {
  // Step 3 consuming the context
  const userName = useContext(UserContext);
  return <span>{userName}</span>;
}
```

### Resources

- [useContext](https://reactjs.org/docs/hooks-reference.html#usecontext)
- [Context API](https://reactjs.org/docs/context.html)
- [tutorial](https://www.digitalocean.com/community/tutorials/react-usecontext)
- [Article](https://dmitripavlutin.com/react-context-and-usecontext/)
