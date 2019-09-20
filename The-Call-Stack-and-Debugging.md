## Call stack
A call stack is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions — what function is currently being run and what functions are called from within that function, etc.

`function greeting() {`
   `// [1] Some codes here`
   `sayHi();`
   `// [2] Some codes here`
`}`
`function sayHi() {`
   `return "Hi!";`
`}`

`// Invoke the `greeting` function`
`greeting();`

`// [3] Some codes here`

The best way I can describe it is the push and pop rule.

## Errors

### Range errors
Try to manipulate an object with some kind of length and give it an invalid length and this kind of errors will show up.

`var foo= []`
`foo.length = foo.length -1 // Uncaught RangeError: Invalid array length`
`console.log(foo) // Uncaught ReferenceError: foo is not defined`

##Debugging

Although there are many other debugging tools the extensions paired with eslint and a console log will generally solve most of the issues so far. I am open to trying new things, so we will see if there are new tools that provide better options.