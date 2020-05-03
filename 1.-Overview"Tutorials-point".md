https://www.tutorialspoint.com/cplusplus/cpp_classes_objects.htm

# C++ Classes and Objects
Classes are the central feature of C++ that supports **Object-Oriented Programming** and are often called **user-defined types**

* An object is created from a class

* It is important to note that the private and protected members can not be accessed directly using direct member access operator (.)

##  Accessing the Data Members

A member function of a class is a function that has its definition or its prototype within the class definition like any other variable.

* scope resolution operator (::)

## C++ Class Access Modifiers
* Data hiding is one of the important features of Object Oriented Programming which allows preventing the functions of a program to access directly the internal representation of a class type. 

* A class can have multiple public, protected, or private labeled sections. 

### The public Members 
* A public member is accessible from anywhere outside the class

### The private Members
* A private member variable or function cannot be accessed, or even viewed from outside the class.

* Only the class and friend functions can access private members.

### The protected Members
* A protected member variable or function is very similar to a private member but it provided one additional benefit that they can be accessed in child classes which are called derived classes.

## C++ Friend Functions 

*  friend function is permitted full access to private and protected members of a class.

A friend's function of a class is defined outside that class's scope but it has the right access all private and protected members of the class. 

* friends are not member functions.

* A vs B là bạn --> B có thể lấy đồ của A. Nhưng không phụ thuộc A. Bất chấp cả private members

## Inline Function

C++ inline function is a powerful concept that is commonly used with classes. If a function is inline, the compiler places a copy of the code of that function at each point where the function is called at the compiler
* To inline a function, place the keyword inline before the function name and define the function before any calls are made to the function. The compiler can ignore the inline qualifier in case defined function is more than a line.

## C++ this Pointer
Friend functions do not have a this pointer, because friends are not members of a class. Only member functions have a this pointer.

## Pointer to C++ Classes

* the member access operator -> operator

## Static Members of a C++ Class


