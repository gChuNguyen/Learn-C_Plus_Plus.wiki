# Introduction
C++ classes are a tool for creating new types
* Class basics
* Concrete user-defined types

# Class Basics
Here is a very brief summary of classes:
* A class is a user-defined type
* A class consists of a set of members: Data members - member functions
* Member functions can define the meaning of initialization (creation), copy, move, and cleanup (destruction)
* Members are accessed using **.** (dot) for objects and **->** for pointers
* Operators, such as **+, !, and []** can be defined for a class.
* A class is a namespace containing its members.
* The **public* members provide the class's interface and the **private** members provide implementation details.
* A **struct* is a **class** where members are by default **public**

**NOTE** X var{7} = X var(7)

## Member Functions
Functions declared within a class definition are called  _member functions_

**We must specify structure/class name**
void Data::init()
## Default Copying
By default, objects can be copied, the copy of a class object is a copy each member.