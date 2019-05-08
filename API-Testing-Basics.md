## What is an API?
API stands for Application Programming Interface. It's a contract between different software that enables applications to talk to each other.

## What is an API Contract?
An API Contract provides details about how the API is designed. The most common form of an API contract today is an OpenAPI Specification (that was formerly known as Swagger).

**Request:**
* Endpoint  
* Headers 
* Body 
	
**Response:**
* Status Code
* Headers
* Body
	
## How to decide what APIs to test?
* Check what are the APIs that are used the most in your application
* Determine what APIs are most critical for your application 
* What APIs you can't afford to go down
* What APIs take long to respond or consume more system resources 

## How to view APIs in browser?
* Chrome (View -> Developer -> Developer Tools)
* Firefox (Tools -> Web Developer -> Toggle Tools)
* Mobile Device - using proxy tools such as Fiddler (for Windows) ,  Charles (for Mac)
	
## How to test API?
1. Select API from the list in Dev Tools under Networks tabs
2. To get API information from Web Developer Tools, right click on selected API & copy as CURL
3. Go to Postman -> Import -> Paste Raw Text and copy the content and click the import button. You'll see very same request created in Postman tool.
4. Click on the Send button to get the response back.
5. Try running the same request after removing the parameters under the header section and see if it still works. This way you can determine the right combination of parameters required for the API to work.
6. Now you have all required information about your API so you can go-ahead & automate this API either using Postman or some other tool of your choice.

**TIP:** Click on Bulk Edit to get rid of extra fields quickly by deleting the fields that are not required.

## POISED API Testing Strategy:
**P - Parameters ->** 
* Test by changing parameter values such that:
  - Valid values must work
  - Invalid values must result in an error
  - Check which parameters are mandatory or optional

**O - Output**
* Change headers and see if output changes accordingly 
* If an error occurs for some parameters, an informative message should be returned in addition to the status code. This will give clues to the developer when things are not right.

**I - Interop**
* See how API interacts with other services. Does changing parameters format breaks consuming application (e.g. Date Format). The information about parameter formats should be clearly indicated in API documentation to avoid such scenarios.

**S - Security**
* Having security at UI level is good but it doesn't secure your API. If API is not secure it could have cross-site scripting attacks. So make sure the parameters don't allow HTML input.

**E - Error**
* Check error returned & exception handling done by API
* Make sure status returned matches the type of error returned by API
* Errors returned by API should provide details about the error, for e.g. if there is a Bad Request Error, it should also specify which parameter value is bad.
* Ideally we should never have a 500 error returned in an API

**D - Data**
* Make sure data is being handled properly by API
* Make sure API provides right data
* Check scalability of API

Note that POISED is not always linear and usually there are interdependences.

## What you need to look for to improve API performance?
* Check Slow response times (>250 ms)
* Make sure there are no duplicate calls being made.
* Check calls frequency, make sure no extra call is being made 
* Check Calls are being made in the right order  
* Check how your services are being used in production (ideally using application monitoring tools)

## Resources:
* Course offered by Amber Race on https://testautomationu.applitools.com

* Restful Booker: An API playground created by Mark Winteringham for those wanting to learn more about API testing and tools. Check out: https://restful-booker.herokuapp.com/

* Medium Article: Acing your API tests: https://medium.com/better-practices/acing-your-apis-what-you-need-to-know-for-test-automation-e3fdba3519b9

* Git Repo: https://github.com/ambertests/explore-with-postman

* Git Repo: Danny Dainton's Postman Resources
