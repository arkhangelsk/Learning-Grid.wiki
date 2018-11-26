There are many ways available to send requests to the REST API during acceptance testing:

1. HTTP - The standard library
* default HTTP module in the standard library.
* No need to install any external dependency.
* It is NOT very user friendly compared to other solutions.
* It requires to parse the response data manually.
* It does not support HTTPS by default, so you need to require the https module instead if required. 
2. [Request](https://github.com/request/request) - Simplied HTTP client
* An easy to use library that deals with HTTP requests
* For promise handling, use Bluebird or switch to request-promise library
2. [Codecept REST API Helper](https://codecept.io/helpers/REST/)
* This helper use unirest to perform requests.
* Provides easy to understand DSL  
3. [Unirest](http://unirest.io/nodejs.html) - Leightweight HTTP Request Client ibrary 
* Provides a cookie jar to store multiple cookies
4. [Axios](https://www.npmjs.com/package/axios) - This is a promise based HTTP client for the browser and node.js
* Make XMLHttpRequests from the browser
* Make http requests from node.js
* Supports the Promise API
* Intercept request and response
* Transform request and response data
* Cancel requests
* Automatic transforms for JSON data
* Client side support for protecting against XSRF
* The request contains the following information:

  data: {},status, statusText, headers, config (the config that was provided to axios with request), request.

5. [node-fetch](https://www.npmjs.com/package/node-fetch) - A light-weight module that brings window.fetch to node.js
* Stay consistent with window.fetch API. 
* Use native promise, but allow substituting it with other popular promise libraries like Bluebird
* Use native Node streams for body, on both request and response.
* Useful extensions such as timeout, redirect limit, response size limit, explicit errors for troubleshooting.

6. [request-promise](https://github.com/request/request-promise)
* [simplified HTTP request client](https://github.com/request/request) 'request' with Promise support. Powered by Bluebird.
* request-promise wraps around request so everything that works with request also works with request-promise

### Cookie Handling:
* [tough-cookie](https://www.npmjs.com/package/tough-cookie)


***

## References:

https://www.twilio.com/blog/2017/08/http-requests-in-node-js.html
