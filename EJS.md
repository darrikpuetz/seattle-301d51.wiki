# EJS 
### EJS is a simple templating language that lets you generate HTML markup with plain JavaScript.
## Use EJS to Template Your Node Application

This is the new jQueryish like way to call items into markup using JavaScript. It looks as if this might be a faster way to get some things done, but I have been wrong before. 

### This is how our file structure should look

- views
----- partials
---------- footer.ejs
---------- head.ejs
---------- header.ejs
----- pages
---------- index.ejs
---------- about.ejs
- package.json
- server.js

## Node Setup
`{`
    `"name": "node-ejs",`
    `"main": "server.js",`
    `"dependencies": {`
        `"ejs": "^1.0.0",`
        `"express": "^4.6.1"`
    `}`
`}`

### This is how we are going to echo the item in which we want using EJS

`<h2>Variable</h2>`
`<p><%= tagline %></p>`


