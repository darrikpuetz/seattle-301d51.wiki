# Promise API

### Promise.all takes an array of promises (technically can be any iterable, but usually an array) and returns a new promise.

### The new promise resolves when all listed promises are settled and the array of their results becomes its result.

### For instance, the Promise.all below settles after 3 seconds, and then its result is an array [1, 2, 3]:

`Promise.all([`
  `new Promise(resolve => setTimeout(() => resolve(1), 3000)), // 1`
  `new Promise(resolve => setTimeout(() => resolve(2), 2000)), // 2`
  `new Promise(resolve => setTimeout(() => resolve(3), 1000))  // 3`
`]).then(alert); // 1,2,3 when promises are ready: each promise contributes an array member`

### If any of the promises is rejected, the promise returned by Promise.all immediately rejects with that error.

`Promise.all([`
  `new Promise((resolve, reject) => setTimeout(() => resolve(1), 1000)),`
  `new Promise((resolve, reject) => setTimeout(() => reject(new Error("Whoops!")), 2000)),`
  `new Promise((resolve, reject) => setTimeout(() => resolve(3), 3000))`
`]).catch(alert); // Error: Whoops!`

### Promise.all(iterable) allows non-promise “regular” values in iterable

## Promise.allSettled

`let urls = [`
  `'https://api.github.com/users/iliakan',`
  `'https://api.github.com/users/remy',`
  `'https://no-such-url'`
`];`

`Promise.allSettled(urls.map(url => fetch(url)))`
  `.then(results => { // (*)`
    `results.forEach((result, num) => {`
      `if (result.status == "fulfilled") {`
        `alert(`${urls[num]}: ${result.value.status}`);`
      `}`
      `if (result.status == "rejected") {`
        `alert(`${urls[num]}: ${result.reason}`);`
      `}`
    `});`
  `});`

### This Goes to This -------->

`[`
  `{status: 'fulfilled', value: ...response...},`
  `{status: 'fulfilled', value: ...response...},`
  `{status: 'rejected', reason: ...error object...}`
`]`

## Promise.race
Similar to Promise.all, but waits only for the first settled promise, and gets its result (or error).

## Concepts of Functional Programming in Javascript

What I learned from this is there are main concepts of how our JavaScript should operate. First, it needs to be clean to read and provide a specific function to solve a problem. It also needs to be able to work with different parameters thrown at it such as empty arrays, nulls, strings, booleans, and integers.
