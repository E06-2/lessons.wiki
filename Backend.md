# Backend

Back with node is written with JavaScript, but the code have difference variation to the code we wrote for the client side. Functions like `alert()` and `promt()` won't work on the backend. 

## Starting a new project

To initialize a new node project, we start creating the `package.json` with the command bellow and following the instructions. 

```bash
npm init
```

 This package gives you important information about your project, which dependencies it needs, how to start, test or serve. 

Running NodeJs code doesn't necessary makes the code a backend or server side programming. We first need to create a server, that is always running and listening for requests. For that we need to use the `http` module from node and specify the port number.

```js
const http = require('http')

http.createServer((req, res) => {
    res.writeHead(202, {'Content-type': 'text/plain'})
    res.end('Hello Text')
}).listen(8080, 'localhost', console.log('Serving on port 8080'))
```

This simple code above **serves** the text `Hello Text` every time we navigate to the address `localhost:8080`.  

## Adding Express to the server

Writing a server with vanilla Node can become very verbose, and to simplify the code base, the express library was created. It eventually become the most popular way of writing web server with node.

First we add the express library with 

```bash
npm i express
```

And rewriting the code above

```js
const express = require('express')
const app = express()

app.get('/', (req, res)=> {
    res.send('Some message')
})

app.listen(8080, () => console.log("App running on port 8080"))
```

As you can see, express takes care of the meta information behind the curtains so we concentrate only our content.

## Creating different routes

When visiting localhost on the correct port number takes you straight to the home page, as seen on the code `app.get('/')`. Ideally you want to have several end points or routes for the app.

```js
app.get('/api', (req, res) => {
    res.json({ name: 'John', age: 21 });
});
```

What the code is telling is that, if you navigate to the page `https://localhost:8080/api` , the response will be a JSON object. You can then use this route to fetch for data to be used on the client application.

We can also send to the application html text to be displayed on the browser

```js
app.get('/home', (req, res ) => {
    res.send(`
        <main>
            <h1>Hello To the home page</h1>
        </main>
    `)
})
```

Navigation to the `/home` end point should be title with the greetings.

### Preventing Cross-Origin Resource Sharing (CORS)

Sending and requesting information to our application from different end points (url), we must explicit allow it by adding the following code in our backend application.

```js
//app.js

const allowCrossDomain = function(req, res, next) {
    res.header('Access-Control-Allow-Origin', "*");
    res.header('Access-Control-Allow-Headers', "*");
    res.header('Access-Control-Allow-Methods', "GET, PUT, POST, DELETE");
    next();
}

app.use(allowCrossDomain);
```

 Anther way is to add the 'cors' library with npm: `$ npm i cors`, and using as such:

```js
const express = require('express')
const cors = require('cors')
const app = express()

app.use(cors())
```

## MVC Patterns

The MVC stands for Model, View and Controller. The View belongs to the client side whereas the Model and Controller belongs to the backend. This is a popular way to organize our code base and make more easier to scale up. 

```sh
.
├── app.js
├── controller
│   └── public.js
├── model
│    └── db.js
├── package.json
└── package-lock.json
```

The above folder structure represents the backend. `app.js` is the entry point where every things starts. Inside the **controller** folder there is a `public.js`, where every communication between the client and the server will be put in here (the logic). 

```js
// app.js

const express = require('express');
const app = express();
const public = require('./controller/public')

// callback function imported from a different file
app.get('/', public.main)

app.listen(8080, () => console.log('App running on port 8080'));

// public.js
exports.main = (req, res) => res.send('some message')
```

## Router

Use the `express.Router` class to create modular, mountable route handlers. A `Router` instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”.

The following example creates a router as a module, loads a middleware function in it, defines some routes, and mounts the router module on a path in the main app.

Create a router file named `router.js` in the app directory, with the following content:

```js
const express = require('express');
const public = require('../controller/public');
const router = express.Router();

router.get('/', public.main);
router.get('/api', public.api);

module.exports = router;
```

Then, load the router module in the app:

```javascript
const router = require('./router/router');

//..

app.use('/', router);
```

## CRUD operations and request body

CRUD stands for Create, Read, Update and Delete. So far we only used the Read part, which is the same as get request. In order oder words, as we enter the url on the web browser and press enter, that is a get request. Or when we fetch an Api without and methods attached. The response will be a text, such as the html document, or a Json object. 

```javascript
// front end
fetch('http://example.com/api')
    .then(response => response.json())
    .then(results => results)
    .catch(err => console.log(err))

// back end
app.get('/api' (req, res) => {
    res.json({name: "Joe", age: 21})
})
```

Handling post request is very similar, however we must send a "body" or extra information to the backend (such as email and password), and we will also receive a response, such in a case of login, that receive a credentials and redirect to another page. 

```js
//frontend
const url = 'http://example.com/login';
const options = {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, pass }),
};

fetch(url, options)
    .then((response) => response.text())
    .then((result) =>  // do something) 
//backend

//importand for parsing JSON
app.use(express.json());

app.post('/login', (req, res) => {
    const { email, pass } = req.body;
    // do something with email pass

    res.send("Some response")
})                 
```

## Database mongodb and mongoose

Using data locally is ok for testing our application, but doesn't do well for production. 

Saving our data in json format in mongodb noSQL database. In our node application we start by installing the mongoose package with `npm i mongoose` and requiring to the file `db.js` inside the config folder.

```js
//db.js
const mongoose = require('mongoose');

const dbURI = 'Your mongo db URI';

const connectDB = async () => {
    try {
        await mongoose.connect(dbURI);
        console.log('Mongo is ready!');
    } catch (err) {
        console.log(err);
        process.exit(1);
    }
};

module.exports = connectDB;

//app.js
// ...
const db = require('./config/db');
db();
//...
```

It is also required that we have an schema that match the 'shape' of how the data is represented. That goes inside the folder **model**. 

```js
// usersModel.js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const users = new Schema({
  email: String,
  pass: String
});

const Blog = mongoose.model('users', users);
module.exports = Blog;
```

Getting data from the data base from our controllers auth

```js
// authController.js
const userModel = require('./model/userModel')

exports.login = (req, res) => {
    const {email, pass} => req.body
    
    userModel.findOne({email, pass}, (err, doc) => {
    if(err) // do something with err
        
    res.send(/*send some info with doc*/)
	})
}
```

## Bcrypt

Short video explanation:
- [Bcrypt & Password Security - An Introduction](https://www.youtube.com/watch?v=O6cmuiTBZVs)

We use bcrypt, to hash (generate random characters) and hide the original password that will be stored on the database. In case the data base is compromised, the hacker won't see the password and try to use to login in different websites (This is also important to use unique password).

This encryption method is slow by design. The slowness is done on propose to make dictionary attack more difficult. 

Two different users might still use the same password, and to store completely unique hashes, we **salt** the password before hashing. Salt adds on additional character to the passward.

Install via npm: 

```bash
npm install bcrypt
```

How to use it: 

```js
const bcrypt = require('bcrypt');
const saltRounds = 10;
const pass = 'letmein';

//hashing 
bcrypt
    .hash(pass, saltRounds)
    .then((hash) => {
        // save data to database
    })
    .catch((e) => console.log(e));

// comparing
bcrypt
    .compare(pass, hashedPass)
    .then((res) => {
        // return true if hashed password matches user pass
    })
    .catch((e) => console.log(e))

// With async/await
(async () => {
    const hashed = await bcrypt.hash(pass, saltRounds);
    console.log(hashed);
})();

(async () => {
    const match = await compare(pass, hashedPass);
    console.log(match);
})();
```

## Authentication ans Authorization (JWT)

- [jwt - introduction](https://jwt.io/introduction)

Often we navigate to pages that are available only to one user, such as your email inbox, or bank account. In order to access those pages you need some personal unique identifier (user-name, email) and a password. Once the website, in this example or email,  establish who you are, you are able to navigate to different pages inside. You can see your inbox, go the the trash folder. And each time you navigate a different page, no further proof of who you are is need. Because your email provider *remembers* you. 

Two concepts from the above paragraph: 

- **Authentication** is the process of verifying a user’s identification  through the acquisition of credentials and using those credentials to  confirm the user’s identity.
-  **Authorization** is the process of allowing authenticated users access to resources. Once the user is logged in, each subsequent request will include the **token** , allowing the user to access routes, services, and resources that  are permitted with that token. 

**JSON Web Token** (JWT) defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be  verified and trusted because it is digitally signed. 

The structure of a JWT is dived in three and separated by dots:

- Header
- Payload
- Signature

```js
/*Header.payload.signature*/
xxxxxxxx.xxyyyyy.zzzzzzzzzz
```

The Header part, consist in meta data,  such as the the type of token and the signing algorithm.

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

The payload, is the information about the user, e.g. name, admin privileges. 

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```

The final part, the signature is used to verify the message wasn't changed along the  way.

```sh
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
```

Tokens, shouldn't be kept longer than necessary, and should therefore expire at some point. (Expiration date/time).

Ideally, token should not be stored in the browser storage (localStorage, cookies). Best practice is to use the `Authorization` headers.

Whenever the user wants to access a protected route or resource, the user agent should send the JWT, typically in the **Authorization** header using the **Bearer** schema. The content of the header should look like the following:

```sh
Authorization: Bearer <token>
```

The server's protected routes will check for a valid JWT in the `Authorization` header, and if it's present, the user will be allowed to access protected resources.

## Express middleware

- [Writing middleware](https://expressjs.com/en/guide/writing-middleware.html)
- [Using middleware](https://expressjs.com/en/guide/using-middleware.html)

Express middle ware looks very similar to the express callback function, except that it has a third parameter called `next`. The job of the `next()` call is to instruct to function to continue to the next call stack. It is common to use this expression when for example checking if the user has authorization to access a specific route. 

```javascript
const express = require('express');
const app = express();

// mounts the json() middleware to use throughout the app
app.use(express.json());

const myLogger = (req, res, next) =>
  console.log('LOGGED')
  next()
}

// 'LOGGED' will print we user navigate to root page.
app.get('/', myLogger, (req, res) => {
    res.send('Hello World!')
})
```









## Resources

- [Node Js guide](https://nodejs.org/en/docs/guides/)
- [Http status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [express guide](https://expressjs.com/en/guide/routing.html)
- [Mongoose docs](https://mongoosejs.com/docs/guide.html)