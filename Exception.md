Crew\Unsplash\Exception
===============






* Class name: Exception
* Namespace: Crew\Unsplash
* Parent class: Exception







Methods
-------


### __construct

    mixed Crew\Unsplash\Exception::__construct(array $message, integer $code, \Crew\Unsplash\Exception|null $previous)

Override the constructor to accept an array instead of a string.

We then transform the array into a string.



* Visibility: **public**


#### Arguments
* $message **array** - &lt;p&gt;Array containing the errors&lt;/p&gt;
* $code **integer** - &lt;p&gt;Error code&lt;/p&gt;
* $previous **[Crew\Unsplash\Exception](Crew-Unsplash-Exception.md)|null** - &lt;p&gt;Previous Exception object&lt;/p&gt;



### getArray

    array Crew\Unsplash\Exception::getArray()

Retrieve the array of errors.



* Visibility: **public**


