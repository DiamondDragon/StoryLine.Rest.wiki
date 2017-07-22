**StoryLine.Rest** library at the moment includes only **HttpRequest** action with provide fluent syntax simplifying HTTP request definition. **HttpRequest** action provide the following major configuration options:
* **Service()** refers to service base address registered in test configuration.
* **Method()** specifies HTTP methods used by request.
* **Url()** specifies relative (or absolute) address. This string should also include query string.
* **Path()** specifies part of url used to by request.
* **QueryParameter()** specifies query parameter appended to value defined by **Path()** method.
* **Header()** addess HTTP request header to collection of request headers.
* **Body()** defines content sent with request.