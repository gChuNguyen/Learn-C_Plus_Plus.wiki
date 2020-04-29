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
By default, objects can be copied, the copy of a class object is a copy of each member.

````
Data d1 = my_birthday; // initialzation by copy
Date d2{my_birthday}; // Initialzation by copy
````

## Access Control
````
FAILED:
  Data dx;
 dx.m = 3; // m is private
````

## Class and struct
````
struct Date2 {
private:
    int d, m, y;
public:
    Data2(int dd, int mm, int yy);
};
````

## Contractors
**When a class has a constructor, all objects of that class will be initialized by a constructor call.**

Arguments:
````
class Date {
    int d, m, y;
public:
    Date(int dd, int mm, int yy); // constructor
    Date(int dd = 0, int mm = 0, int yy = 0); // constructor you can missing arguments
};

Data today = Date(26,6,1983);
Data xmax(25,12,1990);
Data my_birthday; // Error: Initializer missing
Data release1_0(10, 12);

/// Since a constructor defines initialization for a class, we can use the {}-initializer notation:
Date today = Date {23,6,1983};
Date xmas {25,12,1990}; // abbreviated for m
Date release1_0 {10,12}; // error : third argument missing
```

### Explicit Constructors

````
complex<double> d{1}; // implicit conversions {1, 0}
```

Date d1{15};
Date d2 = Date{32}; // Date(123)
````
### In-Class Initializers

### In-Class Function definitions
That is, in-class definition of member functions is for small, rarely modified, frequently used functions.

````
inline void Date::add_month(int n) // add n months
{
     m+=n; // increment the Date’s m
}
````

### Mutability mjuːtəbəl

#### Constant Member Functions
````
class Date {
    int d, m, y;
public:
    int day() const { return d; }
    int month() const { return m; }
    int year() const;
    void add_year(int n); // add n years
// ...
}
````

The const after the (empty) argument list in the function declarations indicates that these functions
do not modify the state of a Date.

##### Physical and Logical Constness

##### mutable (Co the bien doi)
We can define a member of a class to be mutable, meaning that it can be modified even in a const object:

#### Mutability through Indirection

#### Self-Reference
````
void f(Date& d)
{
// ...
     d.add_day(1).add_month(1).add_year(1);
// ...
}

Date& Date::add_year(int n)
{
    if (d==29 && m==2 && !leapyear(y+n)) { // beware of Febr uary 29
        d = 1;
       m = 3;
    }
    y += n;
    return ∗this;
}
````

The expression _*this_ refers to the object for which a member function is invoked

* In a non-const member function of class X, the type of this is X∗. 
* This is considered an rvalue, so it is not possible to take the address of this or to assign to this. 
* Explicit use of this is required for access to members of base classes from a derived class that is a
template (§26.3.7).

#### Member Access
A member of class X can be accessed by applying the. (dot) operator to an object of class X or by
applying the −> (arrow) operator to a pointer to an object of class X. 

``````
//  compiler know a name refers to an X or to an X∗,
void user(X x, X∗ px)
{
    m = 1; // error : there is no m in scope
    x.m = 1; // OK
    x−>m = 1; // error : x is not a pointer
    px−>m = 1; // OK
    px.m = 1; // error : px is a pointer
}

``````

#### [static] Members
A variable that is part of a class, yet is not part of an object of that class, is called a **static** member.

Note that Date{} serves as a notation for the value of Date::default_date.

````
class Date {
   int d, m, y;
   static Date default_date;
public:
   Date(int dd =0, int mm =0, int yy =0);
   // ...
   static void set_default(int dd, int mm, int yy); // set default_date to Date(dd,mm,yy)
};
````
#### Member Types

**Types and type aliases can be members of a class.**

````
template<typename T>
class Tree {
    using value_type = T;
    enum Policy { rb, splay, treeps};
    class Node {
       Node* right;
       Node* left;
       value_type value;
     public:
         void f(Tree*);
    };
    Node* top;
};
template<typename T>
void Tree<T>::Node::f(Tree<T>* p) // Declare the template
{
    top = right;
    value_typ v = p->Node->lelf;
}

````
* A _member class_ (often called a nested class) can refer to types and _static_ members of its enclosing class. 
* A nested class has access to members of its enclosing class, even to private members

# 16.3 Concrete Classes
A class is called _concrete_ if its representation is part of its definition. This distinguishes it from abstract classes which provide an interface to a variety of implementations

**TODO: Read again**

## Helper Functions

## The Significance of Concrete Classes
* to emphasize their similarity to built-in types such as int and char.