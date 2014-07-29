## Rest
### Description
This component is use to give a Restful access to your application. 
It was done mainly oriented for production-ready Single-Page-Application, with a full set of security tools to protect your application.

### Technical informations
At this time, it use [java-spark](https://github.com/perwendel/spark).
You simply declare WebService by annotation on a simple Facade class of buisiness services.

### Quick start
1. Your services class should be declared as a vertigo component
2. It should implements `RestfulService`
3. Add some annotations to your service, like : `@AnonymousAccessAllowed @GET("/anonymousTest")`
4. Add RestManager and it's dependencies to your managers.xml
5. Start your application
6. **It's done**. Just call your webservice : http//:localhost:8088/anonymousTest

### Usage reference
#### Route path syntax
When define a new route, you could use `{myParamName}` syntax to delimitate a path variable used as a parameter.<br/>
Example :<br/> 
`@GET("/contact/{id}")
public Contact getContact(@PathParam("conId") final int contactId) {
..."`<br/>
Will match urls like `http://localhost:8080/contact/134` or `http://localhost:8080/contact/756`<br/>
and call `getContact(134)` or `getContact(756)`

#### Return object
Your result will be automaticly return as Json.
You could return UiContext object as a composite objet. It's a map which can contain a complete page context.
```:java
@GET("/uiContext/{contactIdFrom}/{contactIdTo}")
 	public UiContext testMultiPartBody(@PathParam("contactIdFrom") final long contactIdFrom, @PathParam("contactIdTo") final long contactIdTo) {
 		final UiContext uiContext = new UiContext();
 		uiContext.put("contactFrom", loadContact(contactIdFrom));
 		uiContext.put("contactTo", loadContact(contactIdTo));
		uiContext.put("testLong", 12);
 		uiContext.put("testString", "the String test");
 		uiContext.put("testDate", DateUtil.newDate());
 		uiContext.put("testEscapedString", "the EscapedString \",} test");
 		return uiContext;
	}
```

#### Classes annotations
* `PathPrefix` : Use to add a prefix to all route of a class

#### Methods annotations

#### Parameters annotations

* `Doc` : Add a documentation to your route. Visible when use the default `/catalog` url
* `AnonymousAccessAllowed` : Allow access for anonymous user (Current UserSession.isAuthenticated() == false)
* `SessionLess` : Don't create a new UserSession when calling this route
* `SessionInvalidate` : Invalidate Session on call
* `GET` : Define a GET route
* `POST`
* `DELETE`
* `PUT`
* `PathParam`
* `QueryParam`
* `Validate`
* `ExcludedFields`
* `IncludedFields`
* `AccessTokenPublish`
* `AccessTokenMandatory`
* `AccessTokenConsume`
* `ServerSideSave`
* `ServerSideRead`
* `ServerSideConsume	`
* `AutoSortAndPagination`
* `InnerBodyParam`