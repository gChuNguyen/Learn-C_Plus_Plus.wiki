We can specify how an object of a class is to be initialized by defining a constructor

# Introduction

````
class X {
    X(Sometype) // "ordinary constructor": create an object
    X();        // Default constructor
    X(const X&); // Copy constructor
    X(X&&);     // move constructor
    X& operator=(const X&);  // Copy assignment: clean up target and copy
    X& operator=(X&& ) // move assignment clean up target and move
    ~X(); // Destructor: Cleanup
};
````

There are five situations in which an object is copied or moved:
* As the source of an assignment
* As an object initializer
* As a function argument
* As a function return value
* As an exception

# Constructors and Destructor

## Constructors and Invariants
* A member with the same name as its class is called a constructor.
* A constructor’s job is to initialize an object of its class. Often, that initialization must establish a
class invariant, 

## Destructors and Resources
* Destructors are called implicitly when an automatic variable goes out of scope,
* This style of constructor/destructor-based resource management is called Resource Acquisition
Is Initialization or simply RAII (§5.2, §13.3).
* A type that has no destructor declared, such as a built-in type, is considered to have a destructor
that does nothing.
* A programmer who declares a destructor for a class must also decide if objects of that class can
be copied or moved (§17.6).

## Base and Member Destructors