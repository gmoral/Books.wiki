# Clean Architecture

<img width="523" alt="CA" src="https://github.com/user-attachments/assets/9e068c87-2720-4900-89fa-6136dc59a961" />


So let's tie all this together. What you are looking here, is a diagram of "The Clean Architecture" Here you can see that I've divided the architecture into four layers. Entities, Use cases, controllers and devices. Four layers is convenient for the purpose of this diagram in this discussion, but 

# Use Case
A use case is nothing more and nothing less than a formal description of how a user interacts with a system in orders to achieve a specific goal.

If we're going to have a delivery independent architecture, we need to start with delivery independent use cases. 

# Partitioning

Jacobson reconized that architetures like this have three fundamental kinds of objects. Business objects, which he called **entities**. User interface objects, which he called _**boundaries**_, and use case objects, which he called _**controls**_, but that we will call **_interactors_**, to avoid confusion with model view controller.

<img width="624" alt="SA" src="https://github.com/user-attachments/assets/5a85544d-9728-4141-9e25-3861b7442ef5" />

**Entity objects** are repositories of application independent business rules. The methods on indie objects perform functions that are valid in any of the applications that the entity object can be used in.

**Use cases** are application specific. Use cases are also implemented by interactor objects. Therefore, interactor objects. And that means that any application specific business rule belongs inside of an interactor object.

The interactors achive their goals with application specific logic that calls the application agnostic logic whithin the entities.

<img width="738" alt="AE" src="https://github.com/user-attachments/assets/7b755bac-8913-46ee-9143-176e1ac1d9af" />


One of the jobs of the use case is to accept input data from the user and deliver output data back to the user. This is the job of the third kind of object, the boundary object.

<img width="518" alt="SA" src="https://github.com/user-attachments/assets/1c990fed-701c-4b60-9020-aae06fbba480" />

Boundary objects isolate the use cases from a delivery mechanism and provide a communications pathway between the two. If you've got an MVC system or a console system or a thick client system, all of that delivery stuff is on the far side of the boundary. The use cases on the other side know nothing about it. 

<img width="722" alt="Delivery" src="https://github.com/user-attachments/assets/018c9a03-687a-4313-bbf4-d63f0df3ea80" />

The deliver mechanism gathers user data, wraps it up a neat nice canonical form, ships it to the through to the boundary to the interactors. The interactor then invoke their aplication specific business rules. They go on to manipulate the entity object, and they're aplication agnostic business rule. Finally, they gather the result data together, wrap it up into a nice, canonical form and ship it back through  the boundary to delivery mechanism.
   
<img width="851" alt="SA" src="https://github.com/user-attachments/assets/be874b5a-4b6b-42bf-bf3d-42ce76624184" />

And so the business rules, both the application specific and the application agnostic ones, are strongly decoupled from the delivery mechanism. In the case of delivered system, the whole web framework hangs off the side of the application architecture, the way your appendix hang off the side of your large intestine. And that the way it should be. Whether the application is delivered over the web or an a console, or through a thick client, or even as a set of web services, the delivery mechanism should hang off the side of the primary architecture like an appendix.


Object-Oriented Software Engineering: A Use Case Driven Approach" (1992) - Ivar Jacobson

Applying UML and Patterns: An Introduction to Object-Oriented Analysis and Design and Iterative Development" (2004) - Craig Larman

Writing Effective Use Cases" (2000) - Alistair Cockburn

Clean Architecture" (2017) - Robert C. Martin (Uncle Bob)

# Isolation

# Database

How does the database fit into all of this? Are your entity objects persistent? Do they get stored in a database? If you are using Rails, do your entity objects derive from active record? If you are using Hibernate, is Hibernate fetching your entity objects from the database? Probaby not. Database contain data structures and not business objects?

<img width="524" alt="DB" src="https://github.com/user-attachments/assets/c6a6ce6f-ab6f-4df8-be1f-7d326f61ffc4" />

# Independence

Now, you've heard me preach on and on about dependency management, and if you'll recall, the SOLID principles are dependency management principles. But did it ever occur to you that management of dependencies is the creation of independence? Now, I want you to think about that. What is it that we want to be independent, and what should it be independent of?

<img width="484" alt="IFC" src="https://github.com/user-attachments/assets/e11b40d3-7de0-4e7d-acd3-a41dfed8ffc8" />

First we want independence from change. Now, suppose we've got two modules modules, modules N, which does not change very frequently, but module F, which does change very frequently. Which of these two modules should be independent? Things that don't change very often should be independent of things that do change very often. So N should be independent of F. F should depend on N, if any dependency should exist at all. Now, what about cost? Modules with a high cost of change should be independent. Modules with low cost of change, should depend on modules that have high cost to change. Okay, now what about risk? Let's say we've got modules R. Module R is critical. Any litle bugs in here can really cost a lot of money. The risk is high. But module S is ancillary. Bugs in S, changes in S, don't supply any risk, don't cause any risk. Which of these two modules should be independent? Risky modules should be independent of safe modules.
 
<img width="606" alt="Risk" src="https://github.com/user-attachments/assets/7c673c1c-e5df-46c2-81b5-04a17c15d61f" />

The decople the client from the service allows for independent developability, the teams that develop de client and the server could be isolated from each other. 

<img width="406" alt="CS" src="https://github.com/user-attachments/assets/31493abe-7a48-42d7-b691-4e6134be1d3d" />

The client and the service that are being decoupled, must not depend upon the decoupling mode. Consider de proxy pattern, or better yet, just consider the fact that what we're really trying to do is get one function to call another, regadless of whether we're in a statically linked monolith or all the way out to a service-oriented architecture or microservices. All we're trying to do is get one function to call another, regardless of how many marshaling layers the are in between.  

<img width="572" alt="Decouple Mode" src="https://github.com/user-attachments/assets/cf9b0e80-5616-4a36-b982-011de4beaada" />

All right, so let's say we're got a couple of modules here, the client and the service module, and within the client module there's a function A, and function a wants to call function B inside de service module. Now clearly, if this is a statically linked monolith, or even a dynamically linked nonolith using JAR files or something like that, then this call could be made directly. A could just call B. Or we could pu t an interface in between them, have some interface that B implements, and then A could call B through the interface. That would probably be a little bit better. But now let's say that we want to put a microservice in between them, or maybe some threads in between them, or just simple processes in between them, we're going to hace to marshal that function call somehow an dwe can use the proxy pattern for that. So, we get a proxy that implements the B interface, A calls the B interface, but proxy catches it. And then the proxy marshals the function call across the boundary, wheter it's a microservice boundary using REST, or a thread boundary using a funny little mailbox cues or something like that. They talk to something on the far side, wich we often call a listener, wicht reassembles and unmarchals the call, and then finally makes the call to B. And so, A still calls B without knowing about all this marshaling that's going on. 

All those marshaling techniques, the message cues, or the sockets, or whatever, I mean, all of those can be abstracted away from the original function call and implemented in some kind of low level derivative or implementation, allowing the original function call to remain independent of all that low level marshaling implementation.

<img width="595" alt="Proxy" src="https://github.com/user-attachments/assets/3aca80d2-1f41-4327-85f7-073ec78a865d" />


# Repository

Patterns of Enterprise Application Architecture" (2002) - Martin Fowler

Domain-Driven Design: Tackling Complexity in the Heart of Software" (2003) - Eric Evans

Implementing Domain-Driven Design" (2013) - Vaughn Vernon

Clean Architecture" (2017) - Robert C. Martin (Uncle Bob)

# Pattern Mappers

Patterns of Enterprise Application Architecture" (2002) - Martin Fowler

Domain-Driven Design: Tackling Complexity in the Heart of Software" (2003) - Eric Evans

Implementing Domain-Driven Design" (2013) - Vaughn Vernon

Clean Architecture" (2017) - Robert C. Martin (Uncle Bob)

# Services

Enterprise Integration Patterns" (2003) - Gregor Hohpe & Bobby Woolf

Building Microservices" (2015) - Sam Newman

Implementing Domain-Driven Design" (2013) - Vaughn Vernon

Clean Architecture" (2017) - Robert C. Martin (Uncle Bob)

# Entity / Model / DTO 

<img width="221" alt="Entities" src="https://github.com/user-attachments/assets/581f6cfd-8457-40f3-835b-0f2755ceeee1" />


Patterns of Enterprise Application Architecture" (2002) - Martin Fowler

Domain-Driven Design: Tackling Complexity in the Heart of Software" (2003) - Eric Evans

Implementing Domain-Driven Design" (2013) - Vaughn Vernon

Clean Architecture" (2017) - Robert C. Martin (Uncle Bob)


# Case Study
```swift

enum AuthError: Error {
        case invalidCredentials
        case userNotFound
        case serviceError
}

// MARK: - Domain Layer
struct UserEntity {
    let username: String
    let password: String
    let firstName: String
    let lastName: String
}

// Protocolo del repositorio
protocol AuthRepository {
    func login(username: String, password: String, completion: @escaping (Result<UserEntity, Error>) -> Void)
    func authenticate(username: String, firstName: String, lastName: String, password: String, completion: @escaping (Result<UserEntity, Error>) -> Void)
    func logout()

    
protocol AuthenticateUserUseCase {
    func login(username: String, password: String, completion: @escaping (Result<UserEntity, Error>) -> Void)
    func register(username: String, firstName: String, lastName: String, password: String, completion: @escaping (Result<UserEntity, Error>) -> Void)
    func logout()
}

class AuthenticateUserUseCaseImpl: AuthenticateUserUseCase {
    
    private let repository: AuthRepository
    
    init(repository: AuthRepository) {
        self.repository = repository
    }
    
    func login(username: String, password: String, completion: @escaping (Result<UserEntity, Error>) -> Void) {
        guard !username.isEmpty, !password.isEmpty else {
            completion(.failure(AuthError.invalidCredentials))
            return
        }
        repository.login(username: username, password: password, completion: completion)
    }
    
    func register(username: String, firstName: String, lastName: String, password: String, completion: @escaping (Result<UserEntity, Error>) -> Void) {
        guard !username.isEmpty, !password.isEmpty, !firstName.isEmpty, !lastName.isEmpty else {
            completion(.failure(AuthError.invalidCredentials))
            return
        }
        repository.authenticate(username: username, firstName: firstName, lastName: lastName, password: password, completion: completion)
    }
    
    func logout() {
        repository.logout()
    }
}
  
// MARK: - Data Layer

// Modelo de datos de red
struct UserDTO {
    let username: String
    let password: String
    let firstName: String
    let lastName: String
}

// Modelo de datos de base de datos
struct UserModel {
    let username: String
    let password: String
    let firstName: String
    let lastName: String
}

// Protocolo del servicio de autenticación
protocol AuthService {
    func authenticate(username: String, firstName: String, lastName: String, password: String, completion: @escaping (Result<UserDTO, Error>) -> Void)
}

// Implementación del servicio de autenticación
class AuthServiceImpl: AuthService {
    func authenticate(username: String, firstName: String, lastName: String, password: String, completion: @escaping (Result<UserDTO, Error>) -> Void) {
        DispatchQueue.global().asyncAfter(deadline: .now() + 1) {
            completion(.success(UserDTO(username: username, password: password, firstName: firstName, lastName: lastName)))
        }

        DispatchQueue.global().asyncAfter(deadline: .now() + 1) {
            completion(.success(UserDTO(username: username, firstName: firstName, lastName: lastName)))
        }
    }
}

// Mapper para convertir entre modelos
class UserMapper {
    static func map(from dto: UserDTO) -> UserEntity {
        return UserEntity(username: dto.username, password: dto.password, firstName: dto.firstName, lastName: dto.lastName)
    }
    
    static func map(from model: UserModel) -> UserEntity {
        return UserEntity(username: model.username, password: model.password, firstName: model.firstName, lastName: model.lastName)
    }
    
    static func mapToModel(from entity: UserEntity) -> UserModel {
        return UserModel(username: entity.username, password: entity.password, firstName: entity.firstName, lastName: entity.lastName)
    }
}

// Protocolo de base de datos
protocol UserDao {
    func fetchUser(username: String, password: String) -> UserModel?
    func saveUser(userModel: UserModel)
    func clearUserData()
}

// Implementación de base de datos en memoria
class InMemoryUser: UserDao {
    private var storage: [String: UserModel] = [:]
    
    func fetchUser(username: String, password: String) -> UserModel? {
        if let model = storage[username], model.password == password {
            return model
        }
        return nil

        return storage[username]
    }
    
    func saveUser(userModel: UserModel) {
        storage[userModel.username] = userModel
    }
    
    func clearUserData() {
        storage.removeAll()
    }
}

// Implementación del repositorio
class AuthRepositoryImpl: AuthRepository {
    private let authService: AuthService
    private let userDao: UserDao
    
    init(authService: AuthService, userDao: UserDao) {
        self.authService = authService
        self.userDao = userDao
    }
    
    func login(username: String, password: String, completion: @escaping (Result<UserEntity, Error>) -> Void) {
        if let cachedUser = userDao.fetchUser(username: username, password: password) {
            completion(.success(UserMapper.map(from: cachedUser)))
        } else {
            completion(.failure(NSError(domain: "User not found", code: 404, userInfo: nil)))
        }
    }
    private let authService: AuthService
    private let userDao: UserDao
    
    init(authService: AuthService, databaseManager: UserDao) {
        self.authService = authService
        self.userDao = userDao
    }
    
        }
    
    func authenticate(username: String, firstName: String, lastName: String, password: String, completion: @escaping (Result<UserEntity, Error>) -> Void) {
        authService.authenticate(username: username, firstName: firstName, lastName: lastName, password: password) { result in
            switch result {
            case .success(let userDTO):
                let userEntity = UserMapper.map(from: userDTO)
                self.userDao.saveUser(userModel: UserMapper.mapToModel(from: userEntity))
                completion(.success(userEntity))
            case .failure(let error):
                completion(.failure(error))
            }
        }
    }
    
    func logout() {
        userDao.clearUserData()
    }
}
```
