Should discuss at least 3 potential architecture types including a summary of pros and cons (component, Inheritance, Interface).

A decision on what options we will implement (after client feedback), and why we chose that option/s.

UML diagrams of proposed solutions (at least 2 different diagrams) UML + Game Flow Diagram

The following is a discussion of three potential code architecture techniques that were considered for this projects, their pros and cons, as well as the extent they will or will not be implemented in the development to come. Following this, a high-level outline of the code base will be described through the use of Unified Modeling Language (UML) diagrams.

# **Inheritance**

Inheritance is an idea used in Object-Oriented Programming (OOP) that allows a new class (a **subclass** or **child**) to take on the properties of a pre-existing class (a **base class** or **parent**). It is a powerful concept that allows code to be re-used, rather than rewritten repeatedly, and is the main idea behind OOP principles. The problem Inheritance faces, however, is that it is inherently (ha!) inflexible. It relies on programmers being able to accurately know beforehand what pieces need to be on an object, meaning that if an object needs to change its properties or capabilities on the fly, it may be prohibited by its parent class.

In this project, Inheritance may be implemented, due to its limited scope. However, due to the client requesting modular building and the emphasis on this project being a jumping-off point, (suggesting the need for scalability) we will not be implementing inheritance in our core design architecture.

C# Inheritance with Examples - Tutlane. (n.d.). Www.tutlane.com. https://www.tutlane.com/tutorial/csharp/csharp-inheritance

# Components

Similarly to Inheritance, component architecture is a way of structuring game objects to build complexity for a game. However, instead of creating complexity by building upon an existing class, component architecture breaks large complex code structures into self-contained bits that can be slotted into game objects as needed. This decouples functions from a bigger code-structure, meaning that it is possible to change functionality quickly and as easily as drag-and-dropping components onto game objects. 

This project will be implanting component architecture as a way of assisting in a modular design approach. This is as per the request of the client and their wishes to have a game environment built around prefabs that can be quickly implemented to create multiple levels.


# Interfaces
An interface acts as a contract that outlines what implementing classes must do. It serves as a blueprint that defines a set of functions, properties and events which the implementing class must follow, without providing the details. They enable loose coupling, allowing unrelated classes to share common behaviours while implementing them differently. For example, an interface named IDamageable may be used on both your Player class and Enemy class, but may both take damage in different ways. It is also possible for classes to implement multiple interfaces, allowing objects to combine behaviours in a modular way, promoting polymorphism and flexibility in game systems.

These strengths may also bring about pain points. By obfuscating implementation requirements, it is necessary to jump between files when trying to understand code behaviour, reducing code transparency. With the increased complexity by abstraction, it can also be difficult to refactor interfaces with multiple implementations, resulting in dependencies being affected by any changes.

While it is possible to complete this project without the use of Interfaces, they will be used in the project architecture. The flexibility of interfaces lends them to aid in scalability and building on modular complexity, as well as improving code readability and maintainability by segmenting functionality. 

Weinberger, J. (2024, October 21). Learn to Program with C#: Interfaces – Advanced Unity Tutorial. Gamedevhq.com; gamedev:hq. https://gamedevhq.com/c-sharp-interfaces/

# UML Diagrams
Below is a series of Unified Modeling Language (UML) diagrams. These describe both the composition of the classes that are intended to be used in the project architecture, as well as the Components that will be created for the core features and functionality of this project.


## Class Diagram

<img width="807" height="456" alt="SGD213 Task 2 UML" src="https://github.com/user-attachments/assets/c8ea8dcd-c6f1-4e54-9af9-5a3c9114b757" />

## Component Diagram

<img width="657" height="527" alt="SGD213 Task 2 Component Diagram" src="https://github.com/user-attachments/assets/e09e9d0e-074b-4324-931e-08651ae57e15" />



