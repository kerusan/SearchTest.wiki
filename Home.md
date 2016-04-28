# Welcome to the LightObject wiki home!


This [wiki](https://github.com/mrcarlberg/LightObject/wiki) will try to cover the ins and outs of the [LightObject framework](https://github.com/mrcarlberg/LightObject). The LightObject framework is a Objective-J framework that can be included in a [Cappuccino](http://cappuccino-project.org) application to ask for and recive JSON structured data that will be transformed into Objective-J objects in the application. LightObject is a lightweigth framework based on the concept found in Apples Enterprise Objects Framework (EOF) used in WebObjects. There are also similarities with Apples CoreData framework used in MacOSX desktop applications for easy storing and retrieving of information as objects. Although the named frameworks are so called Object Relational Mapping (ORM) frameworks the LightObject does not map against a relational database rather a specific JSON datastructure. It also uses a REST like protocol when talking to the data source. The datasource can reside on any place defined with an URL. Similar to the CoreData framework it would possible to use local datasources other than DMBS, like local files or databases if a custom LOObjectStore is implemented.

To fetch data one will need some kind of server backend that handles the requests for data used in the client application. There is a generic backend application running under node that can be downloaded called [objj-backend](https://github.com/mrcarlberg/objj-backend). It uses a [PostgreSQL](http://www.postgresql.org) database engine to store the data.


## Contents

[Functionality overview](#head1)


[Model driven Object structure](#head2)


[Common used API](#head3)


[Using predicate to fetch objects](#head4)


[Faulting and lazy fetch](#head5)


[The REST like protocol](#head6)


-----


## <a name="head1"></a> Functionality overview


The LightObject framework has a wide spectre of functionality for constructing and accessing object structures. 

* __A model driven metadata definition of the content and the structure of the data using an Xcode model complient definition.__ 

   It's possible to create the metadata model in Xcode model builder or by hand and let this model reside in the application or on the server. When the application initalizes the LightObject framework it asks the backend for the model. 
   
   Models consists of entities, attributes and relationships to other entities. Each of there have properties that tells the LightObject framework how it should handle them in different situations.
   
   See more in the chapter named [Model driven Object structure](#head2).
   
* __A fetch is defined by specifying the entity and in cases a predicate and/or an operator.__ 

   A fetch is defined using a `LOFetchSpecification` that can have predicates and operators. This makes it easy to fetch the a count or a sorted list of objects if the server backend can handle it. A simple fetch specification can be done like this:
   
   Example:
   
   `var fetchSpecification = [LOFetchSpecification fetchSpecificationForEntityNamed:@"Person"];`
   
   See more in the chapter named [Common used API](#head3) and in the chapter named [Using predicate to fetch objects](#head4).
   
* __Filtering objects is done using a `CPPredicate`.__

   So accessing an object using a primary key or filtering objects of a special entity is done by constructing a predicate similar to the WHERE clause in an SQL statement. It can be an easy predicate like "socialSecurityNumber = '2420129'" or a mode complicated like "firstname = 'Marion' and 'surname like 'M*' and organisation.name = 'Apple'". In the last example there is a relationship between the Person entity and the Organisation entity. 
   
   Example:
   
   `var predicate = [CPPredicate predicateWithFormat: @"firstname like 'J*' and 'surname = 'Bach'"];`
   
* __Objects are localy stored in an `LOObjectContext` who keeps track of changes done.__

   When objects are fetched they are registrated in the `LOObjectContext`. This context keeps track of changes done to the objects and can also tell if the object is stored or newly created. Some other functions are creating new objects of a type, insert objects and delete objects in the context. It also handles the relationship between the objects.
   
* __Requesting objects asyncronously from backend datasource are also done using an `LOObjectContext`.__

   Since the backend data source probably resides at a server elsewhere than the application LightObject is using an asyncronous protocol to request data. Therfore the `LOObjectContext` implements request methods using callbacks. This is nicely handled using a delegate or preferably using a completion handler.
   
   Example:
   
   ```objective-c
    var objectContext = [[LOObjectContext alloc] init];
    var predicate = [CPPredicate predicateWithFormat: @"firstname like 'J*' and 'surname = 'Bach'"];
    var fetchSpecification = [LOFetchSpecification fetchSpecificationForEntityNamed:@"Person"];
    
	[fetchSpecification setQualifier:predicate];
    [objectContext requestObjectsWithFetchSpecification:fetchSpecification 
								  withCompletionHandler:function(persons, statusCode) {
        if (statusCode === 200 && [persons count] > 0) myFetchedPersons = persons;
    }];
   ```

* __Objects can be kept in array controllers and object controllers for easy access.__

   Since bindings is one of the key features in a Cappuccino application LightObject implements a subclass to `CPArrayController` called `LOArrayController`. Using this controller, in connection with the CPObjectController and bindings to views like CPControl subclasses, it is easy to setup a userinterface either using the Xcode InterfaceBuilder or using code. This is the key feature for creating a whole CRUD application in InterfaceBuilder using no code at all.
   

-----


## <a name="head2"></a> Model driven Object structure


Something interesting


-----


## <a name="head3"></a> Common used API


Something interesting


-----


## <a name="head4"></a> Using predicate to fetch objects


Something interesting


-----


## <a name="head5"></a> Faulting and lazy fetch


Something interesting


-----


## <a name="head6"></a> The REST like protocol


Something interesting


-----


## <a name="head7"></a> Examples


Something interesting


-----

