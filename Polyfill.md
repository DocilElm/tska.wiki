# Promise Polyfill
## Importing the required class
Make sure the path to the folder is correct.
```js
import { Promise } from "../tska/polyfill/Promise"
```
## Usage
This section won't go deeply into the usage of a Promise due to it being documented on other parts better than what i could do.<br>
Creating a new promise:
```js
new Promise((resolve, reject) => {})
    .then((args) => {})
    .catch((error) => {})
```
This also supports:
```js
Promise.all()
Promise.resolve()
Promise.reject()
Promise.race()
```
The code inside the callback is the code you need to reject/resolve a promise, this class is made in a way where it allows you to resolve with multiple arguments rather than a single one like normal js Promises do.<br>
The code inside the `then` block is the one that will run if the Promise was resolved properly.<br>
The code inside the `catch` block is the one that will run if the Promise rejects.

# Fetch Polyfill
## Importing the required class
Make sure the path to the folder is correct.
```js
import { fetch } from "../tska/polyfill/Fetch"
```
## Request Options
These are the options that can go along with the request that you are attempting to make.<br>
This is very useful for certain websites that don't allow for every person to make a request or requires a form of authentication.<br>
* `method`: `"GET"|"POST"|"PUT"|"OPTIONS"|"DELETE"` - The method `GET` is set by default
* `timeout` - Time in milliseconds for timeout error
* `readTimeout` - The read timeout in milliseconds (defaults to the same as `timeout` if not set)
* `followRedirect` - Whether to follow the request's redirect or not (`true` by default)
* `headers` - An object with the headers that your request requires
* `json` - Whether to automatically call `JSON.parse()` in the contents or not (`false` by default)
* `fullResponse` - Whether the content result should have the "full" response (`false` by default)
* `body` - The body contents to send to the request
* `form` - The form contents to send to the request
* `multipart` - The multipart contents to send to the request

## Get Data
This is how do a `GET` request with `fetch`
```js
fetch("myurl")
    .then((data) => {
        print(`my data: ${data}`)
    })
    .catch((err) => {
        print(`error: ${err}`)
    })
```
As you can see it is as simple as that, however this data will not be in `json` (if needed) because we did not specify it as `json` data
## Get JSON Data
Simply we do the same as the last step but just add an extra option to our request object
```js
fetch("myurl", { json: true })
    .then((data) => {
        print(`my data: ${JSON.stringify(data, null, 4)}`)
    })
    .catch((err) => {
        print(`error: ${err}`)
    })
```
This data will actually be `json` we `stringify` it to print it because it's a `json` data and if we print it alone it'll print as `[object Object]`
## Post Data
Similar to `GET` but we change the method and add our `body`, the `body` is the one with the important data the data that will be "posted".<br>
Keep in mind that we can also make the resulting data into `json` format doing the similar last step
```js
fetch("myurl", {
    method: "POST",
    body: {
        mytest: "this is a test"
    }
})
    .then((result) => {
        print(`post result: ${result}`)
    })
    .catch((err) => {
        print(`error: ${err}`)
    })
```
## Other Methods
The rest of the methods are pretty self explanatory and these two basically set the base for every other, you don't really need to know more than this so i won't go over them right now since it'll basically just be the same but with a couple of keywords changed.

## Why is there a `request` function?
This is the function that basically handles the entire http request `fetch` is only a "wrapper" that adds the `Promise` that this method requires.<br>
This function isn't necessarily made for the beginners rather for the more advanced people that want to make certain requests while still having SSL Context Factory setup automatically for them.