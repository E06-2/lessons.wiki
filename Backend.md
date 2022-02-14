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

## Resources

-  [Node Js guide](https://nodejs.org/en/docs/guides/)
- [Http status code]([HTTP response status codes - HTTP | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status))