Crew\Unsplash\Photo
===============






* Class name: Photo
* Namespace: Crew\Unsplash
* Parent class: [Crew\Unsplash\Endpoint](Crew-Unsplash-Endpoint.md)





Properties
----------


### $photographer

    private mixed $photographer





* Visibility: **private**


### $parameters

    private array $parameters

All parameters that an endpoint can have.



* Visibility: **private**


### $acceptedHttpMethod

    private array $acceptedHttpMethod = array('get', 'post', 'put')

List of accepted http actions that the application can execute.



* Visibility: **private**
* This property is **static**.


Methods
-------


### find

    \Crew\Unsplash\Photo Crew\Unsplash\Photo::find(string $id)

Retrieve the photo object from the id specified.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $id **string** - &lt;p&gt;Id of the photo to find&lt;/p&gt;



### all

    \Crew\Unsplash\ArrayObject Crew\Unsplash\Photo::all(integer $page, integer $per_page)

Retrieve all the photos on a specific page.

The function retrieve an ArrayObject that contains Photo object.

* Visibility: **public**
* This method is **static**.


#### Arguments
* $page **integer** - &lt;p&gt;Page from which the photos need to be retrieve&lt;/p&gt;
* $per_page **integer** - &lt;p&gt;Number of element in a page&lt;/p&gt;



### search

    \Crew\Unsplash\ArrayObject Crew\Unsplash\Photo::search(string $search, integer $category, integer $page, integer $per_page)

Retrieve all the photos on a specific page depending on search results.
The function retrieve an ArrayObject that contains Photo object.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $search **string** - &lt;p&gt;Retrieve photos matching the search word&lt;/p&gt;
* $category **integer** - &lt;p&gt;Retrieve photos matching the category id&lt;/p&gt;
* $page **integer** - &lt;p&gt;Page from which the photos need to be retrieve&lt;/p&gt;
* $per_page **integer** - &lt;p&gt;Number of element in a page&lt;/p&gt;



### create

    \Crew\Unsplash\Photo Crew\Unsplash\Photo::create(string $filePath)

Create a new photo. The user needs to connect to their account and grant permission to write_photo.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $filePath **string** - &lt;p&gt;Path of the file need to upload&lt;/p&gt;



### photographer

    \Crew\Unsplash\User Crew\Unsplash\Photo::photographer()

Retrieve the user object of the photographer who took the photo.



* Visibility: **public**




### __construct

    mixed Crew\Unsplash\Endpoint::__construct($parameters)

Construct a new endpoint object and set the parameters
from an array.



* Visibility: **public**
* This method is defined by [Crew\Unsplash\Endpoint](Crew-Unsplash-Endpoint.md)


#### Arguments
* $parameters **mixed**



### update

    void Crew\Unsplash\Endpoint::update(array $parameters)

Merge the old parameters with the new one.



* Visibility: **public**
* This method is defined by [Crew\Unsplash\Endpoint](Crew-Unsplash-Endpoint.md)


#### Arguments
* $parameters **array**



### __get

    mixed Crew\Unsplash\Endpoint::__get(string $key)

Magic method to retrieve a specific parameter in the parameters array.



* Visibility: **public**
* This method is defined by [Crew\Unsplash\Endpoint](Crew-Unsplash-Endpoint.md)


#### Arguments
* $key **string**



### __callStatic

    string Crew\Unsplash\Endpoint::__callStatic(string $method, array $arguments)

Validate if the http method is accepted and send an http request to it.

Retrieve error from the request and throw a new error.

* Visibility: **public**
* This method is **static**.
* This method is defined by [Crew\Unsplash\Endpoint](Crew-Unsplash-Endpoint.md)


#### Arguments
* $method **string** - &lt;p&gt;Http action to trigger&lt;/p&gt;
* $arguments **array** - &lt;p&gt;Array containing all the parameters pass to the magic method&lt;/p&gt;



### getArray

    mixed Crew\Unsplash\Endpoint::getArray($responseBody, $object)





* Visibility: **protected**
* This method is **static**.
* This method is defined by [Crew\Unsplash\Endpoint](Crew-Unsplash-Endpoint.md)


#### Arguments
* $responseBody **mixed**
* $object **mixed**



### isGoodRequest

    boolean Crew\Unsplash\Endpoint::isGoodRequest(\Crew\Unsplash\GuzzleHttp\Psr7\Response $response)

Retrieve the response status code and determine if the request was a success or not.



* Visibility: **private**
* This method is **static**.
* This method is defined by [Crew\Unsplash\Endpoint](Crew-Unsplash-Endpoint.md)


#### Arguments
* $response **Crew\Unsplash\GuzzleHttp\Psr7\Response** - &lt;p&gt;of the http request&lt;/p&gt;



### getErrorMessage

    string Crew\Unsplash\Endpoint::getErrorMessage(\Crew\Unsplash\GuzzleHttp\Psr7\Response $response)

Retrieve the error message in the body



* Visibility: **private**
* This method is **static**.
* This method is defined by [Crew\Unsplash\Endpoint](Crew-Unsplash-Endpoint.md)


#### Arguments
* $response **Crew\Unsplash\GuzzleHttp\Psr7\Response** - &lt;p&gt;of the http request&lt;/p&gt;

