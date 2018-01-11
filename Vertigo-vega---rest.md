# Rest
* [Description](#description)
* [Technical informations](#technical-informations)
* [Quick start](#quick-start)
* [Usage reference](#usage-reference)
 * [Route path syntax](#route-path-syntax)
 * [Return object](#return-object)
 * [ServerSide State](#serverside-state)
 * [AccessToken security](#accesstoken-security)
 * [Rate-Limit security](#rate-limit-security)
 * [DtListDelta support](#dtlistdelta-support)
 * [AutoSortAndPagination support](#autosortandpagination-support)
 * [HTTP code](#http-code)
* [Annotations reference](#annotations-reference)
 * [Classes annotations](#classes-annotations)
 * [Methods annotations](#methods-annotations)
 * [Parameters annotations](#parameters-annotations)
* [References](#references)

## Description
This component provides Restful access to your application. It aims Single-Page-Application development. It comes production-ready with a full set of security features that protect your application.
***

## Technical information
At this time, it use [java-spark](https://github.com/perwendel/spark).  
You simply declare Web-service by annotation on a simple Facade class of business services.  
***

## Quick start
1\. Your services class should be declared as a vertigo component  
2\. It has to implement [WebServices](https://github.com/KleeGroup/vertigo/blob/master/vertigo-vega-api/src/main/java/io/vertigo/vega/webservice/WebServices.java)  
3\. Add some annotations to your service method, like:   
```Java 
@AnonymousAccessAllowed 
@GET("/anonymousTest")
```
4\. Add RestManager and it's dependencies to your managers.xml  
5\. Start your application  
6\. **It's done**. Just call your Web-service :  [http//:localhost:8088/anonymousTest] (http//:localhost:8088/anonymousTest)

An embedded WebService class [SwaggerWebServices](https://github.com/KleeGroup/vertigo/blob/master/vertigo-vega-impl/src/main/java/io/vertigo/vega/impl/webservice/catalog/SwaggerWebServices.java)  gives you a useful view of all available services.
Just call  [http//:localhost:8088/swaggerUi] (http//:localhost:8088/swaggerUi)
Or for Api : [http//:localhost:8088/swaggerApi] (http//:localhost:8088/swaggerUi)

***


## Usage reference

### Code examples :
You'll find a lot of usage examples in test code : [TesterRestServices.java](https://github.com/KleeGroup/vertigo/blob/master/vertigo-vega-impl/src/test/java/io/vertigo/vega/rest/TesterRestServices.java)

### Route path syntax
When defining a route, you can use `{myParamName}` syntax to declare a path variable used as a parameter.  
Example:
```Java
@GET("/contact/{id}")
public Contact getContact(@PathParam("conId") final int contactId) {
...
}
```
Will match urls like `http://localhost:8080/contact/134` or `http://localhost:8080/contact/756`  
and then call `getContact(134)` or `getContact(756)`


### Return object
Your result will be automatically serialized to Json when returned.  
It works with UiContext object which is a composite object. This map can contain a complete page context.
```Java
@GET("/uiContext/{contactIdFrom}/{contactIdTo}")
public UiContext testMultiPartBody(@PathParam("contactIdFrom") final long contactIdFrom, @PathParam("contactIdTo") final long contactIdTo) {
 	final UiContext uiContext = new UiContext();
 	uiContext.put("contactFrom", loadContact(contactIdFrom));
 	uiContext.put("contactTo", loadContact(contactIdTo));
	uiContext.put("testLong", 12);
 	uiContext.put("testString", "the String test");
 	uiContext.put("testDate", DateUtil.newDate());
 	return uiContext;
}
```
Result :
```Json
{
	"testDate":"2014-07-29T00:00:00.000Z",
	"contactFrom":{
			"honorificCode":"MR_",
			"name":"Martin",
			"firstName":"Jean"
		},
	"testString":"the String test",
	"contactTo":{
			"honorificCode":"MIS",
			"name":"Dubois",
			"firstName":"Marie"
		},
	"testLong":12
}
```

### Exceptions handler
In case of exceptions, a HTTP code is fixed and a standard Json result is send. There is not much informations for security reason (no stacktrace for example)
```Json
{
  "globalErrors": "Error message or simple class name"
}
```

If a user exception is send (user input or business error), the message is more complete :
```Json
{
  "globalErrors": [ "list of error messages", ...],
  "globalWarnings": [ "list of warning messages", ...],
  "globalInfos": [ "list of infos messages", ...],
  "globalSuccess": [ "list of success messages", ...],
	
  "fieldErrors": { 
    "field1": [ "list of error messages for this field", ...], 
    "field2": [ ... ], 
    ... 
  },
  "fieldWarnings": { /* same structure than fieldErrors but for warnings */ },
  "fieldInfos": { /* same structure than fieldErrors but for infos */ },

  "objectFieldErrors": { 
    "object1": { 
      "field1": [ "list of error messages for this field", ... ],
      "field2": [ ... ],
      ... 
    },
    "object2": { 
      "field1": [ "list of error messages for this field", ... ],
      ... 
    },                        
  "objectFieldWarnings": { /* same structure than objectFieldErrors but for warnings */ },
  "objectFieldInfos": { /* same structure than objectFieldErrors but for infos*/ },
}
```

For Object message, the name of object is the same than the name in request. For object in a list, the name used is : 
`name of the list in request`+ `idx` + index in list (start at 0)
Example : 
```Json
Request : 
{ 
  "persons" : [
    { "name":"Julius", "isValid":"true" },
    { "name":"Bob", "isValid":"true" },
    { "name":"Elmond", "isValid":"false" },
    { "name":"Mark", "isValid":"false" }
  ]
}

Response : 
{
  "objectFieldErrors": { 
    "persons.idx2": { 
      "isValid": [ "personn must be valid" ]
    },
    "persons.idx3": { 
      "isValid": [ "personn must be valid" ],
    }
}
```


### Server-side State
With _Vertigo-vega/rest_ you can manage your data server-side state.
This feature addresses the need to send as few data as possible client-side (required by security or networks constraints), and to always use plain objects in business services to keep them simple. It also helps testing such services that may have variable contract (variable input or output data). Server-side saves are limited in time, linked to userSession and not modifiable. If needed concurrent modifications must be managed in business layer.  
With this feature you can : 
* save object at sending, filter fields to send only those needed
* at return, vega merges old saved data with those sent by client (and filtered again)
* use a plain object in business layers.

For this, you have three annotations :
* `ServerSideSave` : apply on method, it stores the result server-side, reference it with a serverToken id.
* `ServerSideRead` : apply on parameter, it expects a Json object containing some fields and a serverToken reference, it will merge the previous state with received data. All validations are checked like standard calls.
* `ServerSideConsume` : same as ServerSideRead, but consumes serverSide save at call.

Example : 
```Java
@GET("/contact/{conId}")
@ExcludedFields({ "birthday", "email", "passport" }) // All secret fields are excluded
@ServerSideSave  // Full contact data are kept serverSide, exclusion are done on json convert only
public Contact getContact(@PathParam("conId") final long conId) {
	return loadContact(conId);
}

@PUT("/contact/{conId}")
@ExcludedFields({ "birthday", "email", "passport" }) //All secret fields are re-excluded
@ServerSideSave //will save the new state, and returns a new serverToken id
public Contact updateFirstNameContact(
	@ServerSideRead //will read the previous object state from sent serverToken
	@IncludedFields({ "firstName" }) //check accepted/refused fields (or send a forbidden error)
	final Contact contact) {
		saveContact(contact); //save a full object, not just the firstName field, this ensure data consistency
		return loadContact(conId); //returns updated contact
}
```

Request: `GET http://localhost:8088/contact/1`

Response:
```Json
{
	"conId":"1",
	"honorificCode":"MR_",
	"name":"Martin",
	"firstName":"Jean",
	"serverToken":"cb44ab11-4eac-41e9-a3d1-c0fc20ea55e1"
}
```


Request: `PUT http://localhost:8088/contact/1`
```Json
{
	"firstName":"Jean-denis",
	"serverToken":"cb44ab11-4eac-41e9-a3d1-c0fc20ea55e1"
}
```
Response:
```Json
{
	"conId":"1",
	"honorificCode":"MR_",
	"name":"Martin",
	"firstName":"Jean-denis",
	"serverToken":"b04edfef-7385-4d5d-b5ca-23d195c87200"
}
```


### AccessToken security
This feature provides a limited access token. To manage this token developers have to use three annotations :
* `AccessTokenPublish` : apply on method, it generates a random unique token and sets a response header `x-access-token`.
* `AccessTokenMandatory` : apply on method, it ensures the client sent a valid `x-access-token` as request header. If not the server sends a `HTTP 403 FORBIDDEN` `Invalid access token` error.
* `AccessTokenConsume` : same as AccessTokenMandatory, but consumes `x-access-token` at call (token invalidation).



### Rate-Limit security
For security purpose all published web-services in _Vertigo-Vega/rest_ are rate-limited. By default, the limit is set at 150 calls per 15 minutes (sliding window) per user. That's one call every 6 seconds. Anonymous users share this limit among them.
Server sends information in response headers:
* `X-Rate-Limit-Limit` : the rate limit ceiling for that given request
* `X-Rate-Limit-Remaining` : the number of requests left for the M minute window
* `X-Rate-Limit-Reset` : the remaining seconds before the rate limit resets

If limit is exceeded the server issues a `HTTP 429 TOO_MANY_REQUEST` error. Note also this is a per server instance limit.

### DtListDelta support
DtListDelta is a specific object supported by _Vertigo-Vega/rest_ for it's web-service.
It's used for aggregating list modifications : created, updated and deleted objects send from IHM.
The request Json must respect this format: 
```Json
{
	"collCreates": { 
		"clientId1" : { ... object1 ... },
		"clientId2" : { ... object2 ... },
		"clientId2" : { ... object2 ... }
	},
	"collUpdates": { 
		"clientId4" : { ... object4 ... },
		"clientId5" : { ... object5 ... }
	},
	"collDeletes": { 
		"clientId6" : { ... object6 ... },
		"clientId7" : { ... object7 ... }
	}
}
```


Example : 
```Java
@POST("/contacts/delta")
@ExcludedFields({ "birthday", "email", "passport" }) // All secret fields are excluded
public String updateContacts( final DtListDelta<Contacts> contactsDelta) {
                //objects were checked, just like single updates.
		updateContacts(contactsDelta.getCreates(),contactsDelta.getUpdates(),contactsDelta.getDeletes()); 
		return "OK : contacts updated";
}
```

### AutoSortAndPagination support
AutoSortAndPagination annotation is the simplest way to publish a service with sorting and paging.  
You just publish a service which return a DtList and add this annotation.  

Example :
```Java
@AutoSortAndPagination
@GET("/contacts")
public DtList<Contacts> searchContacts( final ContactCriteria contactCriteria) {
    //call specific search service, and return all datas (think to add a cpu/memory/user friendly limit like 250)
		return contactService.search(contactCriteria); 
}
```

**Vega** will keep a copy of the full list and return :
* _header_ : `x-total-count` : the total count of this list
* _header_ : `listServerToken` : the serverSide list's id token, should be resend by client when paging or sorting the list
* _body_ : the sublist in Json format

When client sort or change page, it should send :
* _query_ : `top` : max elements to return
* _query_ : `skip` : offset of first element to return
* _query_ : `sortFieldName` : field name in camelCase to sort by
* _query_ : `sortDesc` : true/false for sort order
* _query_ : `listServerToken` : refering to a serverSide list
* any payloads do you need, just like other services

Note that you can do the same thing within your own service.   
To keep this API, you should just declare a ``` @QueryParam(".") UiListState uiListState``` for your service.   
UiListState is a representation of sublist state, with `top`, `skip`, `sortFieldName`, `sortDesc` and `listServerToken` fields.   

Example :
```Java
@GET("/contacts")
public DtList<Contacts> searchContacts( final ContactCriteria contactCriteria, @QueryParam("") UiListState uiListState) {
    //think to add a total-count metadata to the returned list.
		return contactService.search(contactCriteria, uiListState.getTop(), uiListState.getSkip(), uiListState.getSortFieldName(), uiListState.getSortDesc()); 
}
```


### HTTP Code
Vertigo automatically returns HTTP Code :
* `200 Success` : When things are ok
* `201 Created` : By convention when things are ok and method name starts with 'create'
* `204 No Content` : When things are ok but there is no returning data
* `401 Unauthorized` : No valid session
* `403 Forbidden` : Not enough rights
* `404 Not found` : No service found
* `400 Bad request` : Default returning code
* `422 Unprocessable entity` : Validations or business error
* `429 Too many request` : Anti spam security (must wait for next time window)
* `500 Internal server error` : As it says any server error, should return a message in body

***

## Annotations reference

### Classes annotations
* `PathPrefix` : Used to add a prefix to all route of a class

### Methods annotations
* `Doc` : Adds a documentation to your route. Displayed when calling default `/catalog` url
* `AnonymousAccessAllowed` : Allows access for anonymous user (Current UserSession.isAuthenticated() == false)
* `SessionLess` : Don't create a new Session when calling this route
* `SessionInvalidate` : Invalidates Session on call
* `GET` : Defines a `GET` route for this method. `GET` is use for load-like services. `GET` should have only query parameters, no body and are idempotent (can be call again with same result, if no concurrency of course).
* `POST` : Defines a `POST` route for this method. `POST` is used for save-like services and most business services (archive, send, compute, ...). `POST` could have body payload and are not-idempotent (server state is modified). It's a best practice to decide how successive calls from a same origin should behave (browser back feature or user misbehavior like mutiple click). If necessary a business constraint must prevent such executions.
* `DELETE` : Defines a `DELETE` route for this method. `DELETE` is used for remove-like services. `DELETE` might have body payload and are not-idempotent (it changes the server state).
* `PUT` : Defines a `PUT` route for this method. `PUT` is used for update-like services. `PUT` could have body payload and are idempotent (can be call again with same result, if no concurrency of course).
* `ExcludedFields` : Defines fields to be excluded from output response. Use it for security purpose.
* `IncludedFields` : Defines fields to be included into output response (others are excluded). Use it for security purpose.
* `AccessTokenPublish` : Returns a new AccessToken as header `x-access-token`. This token may be use for a limited time. The token is bounded to one user and can't be use by others. Use it for security purpose.
* `AccessTokenMandatory` : Defines this service as **AccessTokenProtected**. The service will require a valid AccessToken from query header `x-access-token`. Use it for security purpose.
* `AccessTokenConsume` : Defines this service as **AccessTokenProtected**. The service will require a valid AccessToken from query header `x-access-token`. When this service succeeds the token is consumed and can't be reused anymore. Use it for security purpose.
* `ServerSideSave` : Tells the server to keep a saved version of this object server side. The returned json view is completed with a `serverToken` field. This `serverToken` must be sent back by client when interacting with server for this object.

### Parameters annotations
* `PathParam` : maps a parameter from url
* `QueryParam` : maps a parameter from query. Can be url params : `url?id=12&name=martin` or http form params.
* `InnerBodyParam` : maps a parameter from a body json field. The body must be a json object.
* `HeaderParam` : maps a parameter from a header field.
* `Validate` : defines a list of specific `DtObjectValidator`, which must be passed on modified field before the service call. Errors are added into UiMessageStack and send in a 422 (SC_UNPROCESSABLE_ENTITY) Response.
* `ExcludedFields` : Defines fields to be excluded from input request. Use it for security purpose.
* `IncludedFields` : Defines fields to be accept from input request (other are rejected). Use it for security purpose.
* `ServerSideRead` : Tells the server to read a previously saved object and merge it with incoming updates. The partial json object must defined a `serverToken` field which contains the previously saved object reference token. 
* `AutoSortAndPagination` : Adds pagination and sort support for a standard `List<?> loadBy(Criteria crit)` service.

## References
_Some of motivations and inspirations comes from [OWASP](https://www.owasp.org/index.php/REST_Security_Cheat_Sheet#Input_validation_101) and [@veesahni](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api#rate-limiting)_  