# Assertion
Assertions has been designed to add **robustness** in your code.

In java, all is object ... and objects can be null. That's why java logs are filled with nullPointerExceptions.

We recommend
- to avoid null objects
- to check in every constructor and public/pacakage method if objects are not null.
To do this, you just have to use <code>Assertion.checkNotNull</code><br/>

From our experience, strings are quite similar. An empty string is not null, but often does not make sense.
To check this, you can use <code>Assertion.checkNotEmpty</code><br/>


Each java method has
- a contract
- an implementation

Assertions should be used to valid contract.

In this case, you have to check all the arguments of the method : <code>Assertion.checkArgument</code>
- is arg "name" in uppercase
- is number between 0 and 100


An implementation can be seen as a process whith some inputs and an output.

Assertions should be used to valid the output

In this case, you have to use method <code>Assertion.checkState</code> 
- is number I have processed between 0 and 100
- is string I have processed non empty and contains less than 100 characters
 
# Examples
## Assertion.checkNotNull
This assertion check if an object is null<br/>
The following code throw NullPointerException if myObject is null<br/>
<code>Assertion.checkNotNull(myObject);</code><br/>
 you can add an error message with parameters <br/>
```Java
		String id = "id of myObject";
		Assertion.checkNotNull(myObject, "myObject identified by '{0}' can't be null", id);
```

##	Assertion.checkArgNotEmpty 
this assertion throws an IllegalStateException if myString is null or empty (blank characters : white space, \t, \n, \r, \p ...)<br/>
<code>Assertion.checkArgNotEmpty(myString);</code><br/>
you can add an error message with parameters <br/>
```Java
		String id = "id of myString";
		Assertion.checkNotNull(myString, "myString identified by '{0}' can't be null", id);
```

##	Assertion.checkArgument 
this assertion throws an IllegalArgumentException if condition is not valid<br/>
you must add an explicit error message<br/>
```Java
	Assertion.checkArgument(myWeight > 0, "weight '{0}' must be strictly positive", myWeight);
```

This type of assertion must be used just after every method declarartion. 
```Java
public void displayPercent(double percent) {
	Assertion.checkArgument(percent > 0 && percent < 100, "percent '{0}' must be strictly between 0 and 100", percent);
```

##	Assertion.checkState 
this assertion throws IllegalStateException if condition is not valid <br/>
you must add an explicit error message<br/>
```Java
Assertion.checkState(myStatus == 2 || myStatus == 3, "Status '{0}' must be in progress or closed", myStatus);
```

This type of assertion can be used to check validity of a computation. 
```Java
public void buildPercentage() {
	final double result; // here a complex calculation
	result = Math.sin(Math.cos(0.2)) * 50; // anyway result must be a percentage
	Assertion.checkState(result > 0 && result < 100, "percent '{0}' must be strictly between 0 and 100", result);
}
```