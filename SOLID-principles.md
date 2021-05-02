![Banner](https://github.com/devrath/DroidFoodApplication/blob/main/images/solid_principles.png)



| **SOLID principles** |
| --- |
| [```Single responsibility principle```](https://github.com/devrath/DroidFoodApplication/wiki/SOLID-principles#single-responsibility-principle) |
| [```Open closed principle```](https://github.com/devrath/DroidFoodApplication/wiki/SOLID-principles#open-closed-principle) |
| [```Liskov substitution principle```](https://github.com/devrath/DroidFoodApplication/wiki/SOLID-principles#liskov-substitution-principle) |
| [```Interface segregation principle```](https://github.com/devrath/DroidFoodApplication/wiki/SOLID-principles#interface-segregation-principle) |
| [```Dependency inversion principle```](https://github.com/devrath/DroidFoodApplication/wiki/SOLID-principles#dependency-inversion-principle) |


## ``Single responsibility principle``

* A class should have only one job.
* A class should have only one reason to change.
* If the class has two reasons to change, Then the class has to be split up into two components.

## ``Open Closed principle``

* It should be open for extension, but closed for modification.
* If new functionality needs to be added, it should be added as an extension of the class.
* This allows us to abstract the stable functionality.
* If functionality is working and stable and we add a new feature on top of the existing feature for it. Now we will have stable functionality always working.
* Thus the volatile functionality will be in the extended classes and the stable functionality in the extended classes.

## ``Liskov substitution principle``

* Lower level classes can be substituted without affecting higher levels.
* This is achieved using abstract classes and interfaces.

## ``Interface segregation principle``

* We use an interface to advertise the functionality. 
* Many specific interfaces are better than a generic interface.
* Interface just exposes the methods the dependent classes needed and nothing else.

## ``Dependency inversion principle``

* Concrete classes depend on abstract classes and not the other way around.
* Volatile and stable functionalities are encapsulated, having the dependency relationship between the two.
* Framework-specific functionality depends on business logic with a dependency between them.