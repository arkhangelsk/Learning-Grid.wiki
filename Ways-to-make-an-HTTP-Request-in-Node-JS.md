There are many ways available to send requests to the REST API during acceptance testing:

1. [Codecept REST API Helper](https://codecept.io/helpers/REST/) - This helper user unirest to perform requests. 
2. [Unirest](http://unirest.io/nodejs.html) - Leightweight HTTP Request Client ibrary 
* Provides a cookie jar to store multiple cookies
3. [Axios](https://www.npmjs.com/package/axios) - This is a promise based HTTP client for the browser and node.js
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

4. [node-fetch](https://www.npmjs.com/package/node-fetch) - A light-weight module that brings window.fetch to node.js
5. [request-promise](https://github.com/request/request-promise)
* [simplified HTTP request client](https://github.com/request/request) 'request' with Promise support. Powered by Bluebird.
* request-promise wraps around request so everything that works with request also works with request-promise

### Cookie Handling:
* [tough-cookie](https://www.npmjs.com/package/tough-cookie)

