<p align="center"><a><img align="center" src="https://github.com/devrath/droid-offline-application/blob/main/images/mvvm_architecture.png" width="600" height="500" alt="Description" title="Mvvm architecture diagram"></a></p> 


* Here in the diagram we can say the classes below are the dependencies of the classes above.
* This is because the class above depends on the class below.
* best possible way to provide the dependencies needed for the class is to instantiate in the constructor of the class but this is not the correct way.
* Instead of this using the dependency injection methodology, we instantiate the dependencies outside and provide them in the constructor.
* Also we can share the dependencies here thus using only one instance of dependency instead of creating many instances.

