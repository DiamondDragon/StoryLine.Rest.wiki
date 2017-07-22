At the moment **StoryLine.Rest** library contains one expectation which is named **HttpResponse**. This expectation search for request added to actor's artifact collection by **HttpRequest** action. Once matching request is found expectations are evaluated against this response.

The following methods are used to find response which needs to be used for validation:
* Url()
* Service()
* Method()

The following configuration methods are used to define expectations:
* Status()
* ReasonPhrase()
* Header()
* RequestExpectation() 

The following extension methods can be used to write body expectations:
* JsonBody()
* TextBody()
