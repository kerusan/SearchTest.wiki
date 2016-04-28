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

   It's possible to create the metadata model in Xcode model builder or by hand and let this model reside in the application or on the server. Models consists of entities, attributes and relationships to other entities. See more in the chapter named [Model driven Object structure](#head2).
   
* __A fetch is defined by specifying the entity and in cases a predicate and/or an operator.__ 

   A fetch is defined using a `LOFetchSpecification` that can have predicates and operators. This makes it easy to fetch the a count or a sorted list of object if the server backend can handle it. See more in the chapter named [Common used API](#head3) and in the chapter named [Using predicate to fetch objects](#head4).
   
* __Filtering objects is done using a `CPPredicate`.__

   So accessing an object using a primary key or filtering objects of a special entity is done by constructing a predicate similar to the WHERE clause in an SQL statement. It can be an easy predicate like "socialSecurityNumber = '2420129'" or a mode complicated like "firstname = 'Marion' and 'surname = "B*' and organisation.name = 'Apple'". In the last example there is a relationship between the Person entity and the Organisation entity. 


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

