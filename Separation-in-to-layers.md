:sectnums:
:sectlinks:

:tip-caption: :bulb:
:note-caption: :information_source:
:important-caption: :heavy_exclamation_mark:
:caution-caption: :fire:
:warning-caption: :warning:

== What is a service

Services are traditionally found in the infrastructure layer and encapsulate functionality. In the "blue book", E. Evans makes a point of seperating these from domain an application services. 

....
Most SERVICES discussed in the literature are purely technical and belong in the infrastructure layer. Domain and application SERVICES collaborate with these infrastructure SERVICES.

Eric, Evans. Domain-Driven Design (S.106). Pearson Education. Kindle-Version. 
....

Of course it is all about seperating the logic by layers. 

|=======================
|Infrastructure Layer    | abc
|Application Layer    | def
|Domain Layer    | ghi
|======================


== Role of the Services in the Application and Domain Layer

Together the services should implement the functionality offered to a caller by orchestrating the logic inside the domain objects. 

== Differentiating between Application Services and Domain Services

When designing the services in the domain and application layer the separation of concerns is not obvious. 

....

abc

....
