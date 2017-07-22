**StoryLine.Rest** library at the moment includes only **HttpRequest** action with provide fluent syntax simplifying HTTP request definition. **HttpRequest** action provide the following major configuration options:
* **Service()** refers to service base address registered in test configuration.
* **Method()** specifies HTTP methods used by request.
* **Url()** specifies relative (or absolute) address. This string should also include query string.
* **Path()** specifies part of url used to by request.
* **QueryParameter()** specifies query parameter appended to value defined by **Path()** method.
* **Header()** addess HTTP request header to collection of request headers.
* **Body()** defines content sent with request.

## Service()
Method is used to refer to endpoint registered in configuration of **StoryLine.Rest** library. If only one endpoint is registered this method may not be called. Library will automatically treat the only registered endpoint as default one.

## Method()
Defines HTTP method used by request. This method is accept one of the following values: HEAD, GET, POST, PUT, DELETE. Values are not case sensitive but it's recommended to use upper case strings.



