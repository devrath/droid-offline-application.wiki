| **Clean Architecture** |
| --- |
| [```Layered diagram```](https://github.com/devrath/DroidFoodApplication/wiki/Clean-Architecture/_edit#clean-architecture-layered-diagram) |
| [```What is it```](https://github.com/devrath/DroidFoodApplication/wiki/Clean-Architecture/_edit#what-is-clean-architecture) |
| [```Advantages```](https://github.com/devrath/DroidFoodApplication/wiki/Clean-Architecture/_edit#advantages-of-clean-architecture) |
| [```Components```](https://github.com/devrath/DroidFoodApplication/wiki/Clean-Architecture/_edit#components-of-clean-architecture) |

---

### ``Clean architecture layered diagram``
![Banner](https://github.com/devrath/DroidFoodApplication/blob/main/images/cleanarchitecture.png)

* From the diagram, we can see that lower-level `Entities` basically define `Enterprise business rules`.
* Next to it is use cases, We can see that arrows from `use case layer` that encompasses `Application business rules` point to `Entities`. The `Entities` cannot use anything from the `use case layer`.
* `Entities` apply to the whole business in general. `Use cases` are how you use those `entities(Business rules)`. Then the green color layer contains things like `controllers`, `presenters`, `etc`, This layer prepares the data and passes it into an upper layer which is `presenter`. The presenter is the blue layer which is dealing with how the data is presented to the user.

---

### ``What is clean architecture``

* It is a way to organize the project to achieve `maintainability` and `scalability`.
* Mantra is to have one concern per component - > Meaning each piece of our architecture does only one thing and nothing else.
* If one component has 2 concerns or more, Then we need to split them up so that we have one concern each.
* It is structured in layers of dependency. One layer depends on another layer and kind of has a relationship.
* Implementation layers depends on abstract layers meaning how we implement something to depend on what we implement
* It is not specific to mobile development, It, not a mobile architecture, It's a software development architecture 

### ``Advantages of clean architecture``

* `Strict architecture`, So it's not easy to make mistakes.
* `Business logic is encapsulated`, So it's to use and test.
* `Enforcement` of dependencies through encapsulation.
* `Parallel` development.
* `Highly scalable`, we can grow a small project with clean architecture to a large project without bumping into problems.
* `Easy` to understand and maintain. 
* `Testing` is facilitated.

---

### ``Components of clean architecture``

| **Entities** | **Usecases** | **Controllers,Presenters** |  **Infrastructure** |
| --- | --- | --- | --- |
| It is the innermost layer | They are the set of actions that need to be taken on the entities, Things like what we can do with the data | It simply takes the data from the use cases and sends into wherever needed, simply presented to the upper layer | This layer determines how the data is interpreted and presented |
| This usually relates to `POJO's`  | They contain no dependencies related to android system | Here we depend on a lot of interfaces, these interfaces, These interfaces define what each `controller/presenter` does | This is the most volatile layer, This is the reason we separate the layers so that changes come up, the other layers are not affected |
| They store data and do nothing much | They don't know how the result is going to be used | From the use case layer this layer presents the data to the upper layer in forms like `XML/JSON so the outer layer can use them | This layer via the interface interact with lower layer to get the data and display it |
|  | Use case is like a `black box, you put the data in and later take the data out, it doesn't know how data is used  | Here we have framework related components of android | This layer is highly dependent on the framework like `activity/fragment` |