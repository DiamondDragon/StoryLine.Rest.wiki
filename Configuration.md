In order to start using of **StoryLine.Rest** the following configuration actions must be performed:
* Register all services which expected to be used during test development
* Register assemblies which needs to be scanned to find embedded resources used to validate response results.

## Registration of service endpoints.
In order to register endpoint the following lines needs to be added:

    StoryLine.Rest.Config.AddServiceEndpont("Membership", "http://base1.address");
    StoryLine.Rest.Config.AddServiceEndpont("Porfolio", "http://base2.address");

This registration must happen once for test execution session. The following restrictions must be taken into consideration:
* Service names must be unique.
* Base address must be valid absolute path. 
Once service registered it can be used by **HttpRequest** action as follows:
    .Performs<HttpRequest>(x => x
        .Method("POST")
        .Service("CRM")
        .Url("/aaaaa"))


