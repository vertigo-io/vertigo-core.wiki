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
This component is use to give a Restful access to your application. 
It was done mainly oriented for production-ready Single-Page-Application, with a full set of security tools to protect your application.
***

## Technical informations
At this time, it use [java-spark](https://github.com/perwendel/spark).  
You simply declare WebService by annotation on a simple Facade class of buisiness services.  

***

## Quick start
1\. Your services class should be declared as a vertigo component  
2\. It should implements `RestfulService`  
3\. Add some annotations to your service, like:   
```Java 
@AnonymousAccessAllowed 
@GET("/anonymousTest")
```
4\. Add RestManager and it's dependencies to your managers.xml  
5\. Start your application  
6\. **It's done**. Just call your webservice :  [http//:localhost:8088/anonymousTest] (http//:localhost:8088/anonymousTest)

A embedded service `SwaggerRestServices` give you a usefull view of all your services.
Just call  [http//:localhost:8088/swaggerUi] (http//:localhost:8088/swaggerUi)

***


## Usage reference

### Code examples :
You could find a lot of usage examples in test code : [TesterRestServices.java](https://github.com/KleeGroup/vertigo/blob/master/vertigo-vega-impl/src/test/java/io/vertigo/vega/rest/TesterRestServices.java)

### Route path syntax
When define a new route, you could use `{myParamName}` syntax to delimitate a path variable used as a parameter.  
Example:
```Java
@GET("/contact/{id}")
public Contact getContact(@PathParam("conId") final int contactId) {
...
}
```
Will match urls like `http://localhost:8080/contact/134` or `http://localhost:8080/contact/756`  
and call `getContact(134)` or `getContact(756)`


### Return object
Your result will be automaticly return as Json.  
You could return UiContext object as a composite objet. It's a map which can contain a complete page context.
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


### ServerSide State
With _Vertigo-vega/rest_ you can managed a serverSide state of your datas.   
The main purpose of this feature, is to response to the need of sending as few as possible datas to client side (motivated by security or networks contraints), and the need to always use plain objects in business services to keep them simpler (it's a plague to make services which accept variable-geometry datas. And can't  be correctly test).  
ServerSide saves are limited in time, link to userSession and unmodifiable. If needed concurrent modifications must be managed in business layer.  
With this feature you can : 
* save object at sending, filter fields to send only those needed
* at return, vega merge old saved data with those send by client (and filtered again)
* use a plain object in business layers.

For this, you have three annotations :
* `ServerSideSave` : use on method, it keep the result serverSide, reference it with a serverToken id.
* `ServerSideRead` : use on parameter, it wait a json object with some field and the serverToken reference, and will merge the previous state with datas received. All validations are check like standard calls.
* `ServerSideConsume` : same as ServerSideRead, but consume serverSide save at call.

Example : 
```Java
@GET("/contact/{conId}")
@ExcludedFields({ "birthday", "email", "passport" }) // All secret fields are excluded
@ServerSideSave  // Full contact datas are keep serverSide, exclude are done on json convert only
public Contact getContact(@PathParam("conId") final long conId) {
	return loadContact(conId);
}

@PUT("/contact/{conId}")
@ExcludedFields({ "birthday", "email", "passport" }) // All secret fields are re-excluded
@ServerSideSave //will save the new state, and return a new serverToken id
public Contact updateFirstNameContact( //
	@ServerSideRead // will read the previous object state from serverToken send
	@IncludedFields({ "firstName" }) //check accepted/refused fields (or send a forbidden error)
	final Contact contact) {
		saveContact(contact); //save a full object, not just the firstName field, this ensure data coherence
		return loadContact(conId); //return updated contact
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
This feature provided a limited access token. To managed this token developpers could use three annotations :
* `AccessTokenPublish` : use on method, it generate a random unique token and send it in response header `x-access-token`.
* `AccessTokenMandatory` : use on method, it ensure the client send a valid `x-access-token` in request header. If not the server send a `HTTP 403 FORBIDDEN` `Invalid access token` error.
* `AccessTokenConsume` : same as AccessTokenMandatory, but consume `x-access-token` at call.



### Rate-Limit security
For security purpose all published webServices in _Vertigo-Vega/rest_ are rate-limited.   
By default there is a limit of 150 calls in a 15 minutes windows by users. Anonymous users shared this limits.  
Server send informations in response headers:
* `X-Rate-Limit-Limit` : the rate limit ceiling for that given request
* `X-Rate-Limit-Remaining` : the number of requests left for the M minute window
* `X-Rate-Limit-Reset` : the remaining seconds before the rate limit resets

If limit exedeed the server response a `HTTP 429 TOO_MANY_REQUEST` error.  

### DtListDelta support
DtListDelta is a specific object supported by _Vertigo-Vega/rest_ for it's WebService.
It's use for binding list's modifications : created, updated and deleted objects send from IHM.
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
AutoSortAndPagination annotation is the simpliest way to publish a service with sorting and paging.  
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
To keep this API, you should just declared a ```Java @QueryParam(".") UiListState uiListState``` for your service.   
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
Vertigo use to return some HTTP Code automaticly:
* `200 Success` : When things are ok
* `201 Created` : By convention when things are ok and method name starts with 'create'
* `204 No Content` : When things are ok but there is no returning data
* `401 Unauthorized` : No valid session
* `403 Forbidden` : Not enought rights
* `404 Not found` : No service found
* `400 Bad request` : Default returning code
* `422 Unprocessable entity` : Validations or business error
* `429 Too many request` : Anti spam security (must wait for next time window)
* `500 Internal server error` : As it says any server error, should return a message in body

***

## Annotations reference

### Classes annotations
* `PathPrefix` : Use to add a prefix to all route of a class

### Methods annotations
* `Doc` : Add a documentation to your route. Visible when use the default `/catalog` url
* `AnonymousAccessAllowed` : Allow access for anonymous user (Current UserSession.isAuthenticated() == false)
* `SessionLess` : Don't create a new Session when calling this route
* `SessionInvalidate` : Invalidate Session on call
* `GET` : Define a `GET` route for this method. `GET` is use for load-like services. `GET` should have only query params, no body and are idempotent (can be call again with same result, if no concurrency of course).
* `POST` : Define a `POST` route for this method. `POST` is use for save-like services and lots of buisiness services (archived, send, compute, ...). `POST` could have body payload and are not-idempotent (it mainly change the server state). Its a best practice to thing about recall of these services : if necessary a buisiness constraint must say it can't be done.
* `DELETE` : Define a `DELETE` route for this method. `DELETE` is use for remove-like services. `DELETE` might have body payload and are not-idempotent (it change the server state).
* `PUT` : Define a `PUT` route for this method. `PUT` is use for update-like services. `PUT` could have body payload and are idempotent (can be call again with same result, if no concurrency of course).
* `ExcludedFields` : Defined a list of fields to excluded from output response. Its use for security purpose.
* `IncludedFields` : Defined a list of fields to included from output response (other are rejected). Its use for security purpose.
* `AccessTokenPublish` : Return a fresh AccessToken in header `x-access-token`. This token could be use for a limited time. The token is bind to one user and can't be use by others. Its use for security purpose.
* `AccessTokenMandatory` : Defined this service as **AccessTokenProtected** it need a valid AccessToken from header `x-access-token`. Its use for security purpose.
* `AccessTokenConsume` : Defined this service as **AccessTokenProtected** it need a valid AccessToken from header `x-access-token`. When this service succeded the token is consume and can't be use anymore. Its use for security purpose.
* `ServerSideSave` : Tell the server to keep a saved version of this object server side. The returned json view is completed with a `serverToken` field. This `serverToken` must be send back by client when interacting with server for this object.

### Parameters annotations
* `PathParam` : map a parameter from url
* `QueryParam` : map a parameter from query. Can be url params : `url?id=12&name=martin` or http form params.
* `InnerBodyParam` : map a parameter from a body json field. The body must be a json object.
* `HeaderParam` : map a parameter from a header field.
* `Validate` : defined a list of specific `DtObjectValidator`, wich must be passed on modified field before the service call. Errors are added into UiMessageStack and send in a 422 (SC_UNPROCESSABLE_ENTITY) Response.
* `ExcludedFields` : Defined a list of fields to excluded from input request. Its use for security purpose.
* `IncludedFields` : Defined a list of fields to accept from input request (other are rejected). Its use for security purpose.
* `ServerSideRead` : Tell the server to read a previously saved object and merge it with incoming updates. The partial json object must defined a `serverToken` field with the previous token. 
* `AutoSortAndPagination` : Add a pagination and sort support for a standard `List<?> loadBy(Criteria crit)` service.

## References
_Some of motivations and inspirations comes from [OWASP](https://www.owasp.org/index.php/REST_Security_Cheat_Sheet#Input_validation_101) and [@veesahni](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api#rate-limiting)_  