The architecture used in this project is based on the [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

## Clean Architecture
The clean architecture is a way of structuring and organizing software systems that places a strong emphasis on maintainability, adaptability, and long-term viability.

![Clean Architecture Diagram](https://github.com/lutzzdias/artisync/assets/80894260/02c48019-4d61-423c-966e-b59369def9aa)

One of the fundamental ideas behind clean architecture is the clear separation of different concerns within a software system. Instead of a monolithic and tightly coupled structure, clean architecture advocates breaking down the application into distinct layers, each with a specific role and responsibility. 

These layers often encompass the innermost core of business logic (_Domain_), intermediate layers that encapsulate application-specific use cases (_Service_), and the outermost layer representing user interfaces and external frameworks (_Repository, Controller and Infra_). This separation ensures that changes in one part of the system don't inadvertently impact other parts, making the codebase more resilient and easier to maintain.

### Domain
This layer is responsible for the core of the application. Everything defined here must be agnostic to implementation details. This means that if the database, the communication protocol (REST), the ORM, etc, changes this layer will not be affected.

The way of making this work in code is using interfaces. The Domain specifies how the outer layers should be implemented through interfaces, this way, we can call methods and access attributes that the outer layers will also have, guaranteed by the interfaces.

In this project, the domain consists of, basically, entities and interfaces. Although one could also add use-cases (core logic), I decided to keep logic in the service layer.

**TODO:** Check whether the entities really should have all those helper methods (fromCreateDto, fromUpdateDto, fromSchema, toSchema)
**TODO:** Entities must also have validation for their attributes

#### Example
In this project we have an `Article` entity. Everything defined within it's entity is pure typescript, there are no annotations from the ORM we decided to use (TypeORM). Instead, we create an _Interface_ that has all the properties defined in our entity. Through this interface, we can, later, implement our ORM specific schema.

This makes it easier for possible future ORM changes and also allows us to use more than one ORM, if needed, without a lot of work.

### Service
The service layer contains all the logic necessary to make our project work. It has access to the _Domain_ layer, and it should remain agnostic of all the outer layers.

The idea is that all the program needs to perform the logic necessary is the data (defined in the domain layer), thus, there is no need of external information, such as database/ORM specific implementations.

#### Example
Again, using the Article module as an example.
The ArticleService has all the logic necessary for performing the main operations of our application. In this case, the operations are basically a CRUD (Create, Read, Update and Delete), with some additional logic within each method.

However, in order to perform said operations, we need to access the database. The database is accessed through a repository, which contains ORM specific code. In order to prevent making our service dependent on the implementation of TypeORM, the service only knows what is available on the repository interface (_IArticleRepository_).

The place where we define the interface implementation is actually the `article.module`.
In the providers of the module, we specify that to all classes that import the `IArticleRepository` we will actually provide the `ArticleRepository`, the implementation.

This way, our service know nothing of the outer layers. If we change our ORM in the future, we will only have to change the Implementation and it will automatically work with our previous service.

### Adapters
The layer of the adapters is responsible for making the external APIs accessible to our inner layers.

They basically get the external APIs (eg. REST, PostgreSQL, TypeORM, etc) and implement the necessary logic while implementing our previously defined interfaces.

#### Example
Currently, all the external APIs we are using are the database, the ORM and the HTTP communication protocol. The necessary logic for each of these specific tools are implemented, respectively, in the `repository/technology/repository`, `repository/technology/schema` and `controller/` folders.

##### Database
The database access is implemented in the repository, it implements the IRepository specified in the domain layer using the database/ORM specific methods and making our own methods available (eg. ORM uses find while our inner layers use getAll)

##### Schema
The schema is responsible for converting our entity to a table within the database. The schema basically implements the interface defined in the domain layer, while using the technology specific annotations to provide the necessary config for the table.

##### Controller
The controller makes our service methods available to clients using the REST protocol.
It uses nest's annotators to specify REST methods, such as _POST, PATCH, GET,_ etc.

#### Frameworks and Drivers
These are the external tools, they do not have any logic and are accessed through our adapters by our inner layers.

The only coding we have to do for them is setting up the necessary config, such as the database and ORM configuration present in the `infra/gateways/database` folder. If we end up using more external APIs and applications, new folders would be created within the `infra/gateways/` folder.



