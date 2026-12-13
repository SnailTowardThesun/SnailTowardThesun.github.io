---
lang: en
author: SnailTowardThesun
title: C++ Object Model
categories: C++
tags: [C++]
---

# C++ Object Model

A long time ago, I bought the book *Inside the C++ Object Model*. When I first picked it up, I spent quite a while reading through it and found it tremendously rewarding. Recently, I noticed that the details from the book had begun to fade from my memory. Following the old saying that faint ink is better than a sharp memory, I decided to take some time to organize the most important concepts—especially those that actually come up in day-to-day engineering work. Today is the first post, offering a systematic overview of the C++ object model.


## A Simple Object Model

In the simple object model, an object consists of a sequence of slots. Each slot is a pointer whose target address corresponds to a member object or member function defined in the class.

For example, given a class definition:

```
class foo {
public:
    foo();
    ~foo();

    int number;
    int add();
};
```

After instantiating an object `obj`, the layout of `obj` is as follows:

| slot | meaning |
| --- | --- |
| 0 | pointer to foo() |
| 1 | pointer to ~foo() |
| 2 | pointer to number |
| 3 | pointer to add(int num) |

In this model, differences in member types do not lead to varying per-slot storage requirements—every object has a uniform size of `number of members x sizeof(pointer)`.

> Note: This simple object model was only a conceptual design and was never actually adopted in C++. However, the idea of pointers to members was carried forward into the real C++ object model.


## A Table-Driven Object Model

Unlike the simple object model, the table-driven model separates data members from member functions. An object holds two pointers: one pointing to a table storing all data members, and the other pointing to a table storing pointers to all member functions.

For example, consider the following class:

```
class foo {
public:
    foo();
    ~foo();

    int number;
    int count;

    int add();
    int subtract();
    int multiplied();
    int divided();
};
```

After instantiating `obj`, its storage layout looks like this:

| pointer | table | table member |
| --- | --- | --- |
| data pointer | data table | number |
| | | count |
| function pointer | function table | pointer to add |
| | | pointer to multiplied |
| | | pointer to divided |

> Note: This table-driven object model was not adopted by C++ either, though the concept of a member function table was later embraced for implementing virtual functions.


## The C++ Object Model

Originally designed by Bjarne Stroustrup, the C++ object model evolved from the simple model, with the following layout rules:

* `Nonstatic data members` are placed directly inside each class object.

* `Static data members` are stored outside all class objects in a single shared location.

* `Non-virtual member functions (both static and nonstatic)` are stored outside all class objects.

* Each class object with virtual functions contains a hidden pointer named `vptr`, which points to a `virtual table` storing pointers to all `virtual functions` defined by the class.

### C++ Object Model Without Inheritance

Consider the following class:

```
class foo {
public:
    foo();
    ~foo();

    int number;
    static int count;

    int add();
    static int subtract();
    virtual int multiplied();
    virtual int divided();
};
```

After instantiating `obj`, its storage layout is:

| location | member | table member |
| --- | --- | --- |
| obj | number | --- |
| | vptr | pointer to multiplied() |
| | | pointer to diviede() |
| out of obj | count | |
| | add() | |
| | substract() | |


### C++ Object Model Under Single Inheritance

Under single inheritance, a derived class object contains all `nonstatic data members` from its base class and has access to all `static` data members as well as both `static` and `nonstatic` member functions. For `virtual functions`, if the derived class overrides a virtual function from the base class, its pointer overwrites the corresponding entry in the `virtual table`.

```
class Point2D {
public:
    int x;
    int y;

    static int count;

    int get_x();
    int get_y();

    virtual int foo();

    static int get_count();
};

class Point3D_0 : public Point2D {
public:
    int z;

    int get_z();
};

class Point3D_1 : public Point2D {
public:
    int z;

    int get_z();

    virtual int foo();
};
```

Memory layout of `Point2D obj`:

| location | member | table member |
| --- | --- | --- |
| obj | x | --- |
| | y | --- |
| | vptr | pointer to Point2D::foo() |
| out of obj | Point2D::count | |
| | Point2D::get_x() | |
| | Point2D::get_y() | |
| | Point2D::get_count() | |


Memory layout of `Point3D_0 obj`:

| location | member | table member | table member |
| --- | --- | --- | --- |
| obj | Point2D | Point2D::vptr | pointer to Point2D::foo() |
| | | Point2D::x | --- |
| | | Point2D::y | --- |
| | z | --- | |
| out of obj | Point2D::count | | |
| | Point2D::get_x() | | |
| | Point2D::get_y() | | |
| | Point2D::get_count() | | |


Memory layout of `Point3D_1 obj`:

| location | member | table member | table member |
| --- | --- | --- | --- |
| obj | Point2D | Point2D::vptr | pointer to Point3D::foo() |
| | | Point2D::x | --- |
| | | Point2D::y | --- |
| | z | --- | |
| out of obj | Point2D::count | | |
| | Point2D::get_x() | | |
| | Point2D::get_y() | | |
| | Point2D::get_count() | | |


### C++ Object Model Under Multiple Inheritance (Non-Diamond)

In multiple inheritance (non-diamond), a derived class object contains the `nonstatic data members` of all its base classes and can access all `static` data members and `static` / `nonstatic` member functions. However, note that `member variables or functions (static or nonstatic) across different base classes must not have conflicting names` when accessed unqualified; otherwise, the lookup from the derived object is ambiguous and causes a compilation error.

For `virtual functions`, if the derived class does not override them, calling an ambiguous virtual function across base classes will also fail to compile. If the derived class overrides the `virtual function`, the overriding entry is placed in the virtual table of the first declared base class.

```
class base1 {
private:
	int a1{ 1 };
public:
	virtual void print() {
		std::cout << "base 1" << std::endl;
	}

	int get_1() { return a1; };
};


class base2 {	
private:
	int a2{ 2 };
public:
	
	virtual void print() {
		std::cout << "base 2" << std::endl;
	}

	int get_2() { return a2; };
};

class child : public base1, public base2 {
private:
	int c{ 0 };
public:
	virtual void print() {
		std::cout << "child" << std::endl;
	}
};
```

Memory layout of `child obj`:

| location | member | member | member |
| --- | --- | --- | --- |
| obj | base1 | base1::vptr | pointer to child::print() |
| | | base1::a1 | --- |
| | base2 | base1::vptr | pointer to base2::print() |
| | | base2::a2 | --- |
| | c | --- | --- |
| out of obj | base1::get_1() | --- | --- |
| | base2::get_2() | --- | --- |


### C++ Object Model Under Diamond Inheritance

Diamond inheritance occurs when a base class is inherited multiple times along different paths by a derived class, resulting in multiple base subobjects inside the derived object. When the derived object accesses a member of that shared base class, the reference becomes ambiguous and leads to unpredictable behavior. To solve this problem, the C++ object model introduces virtual inheritance.

With virtual inheritance, the derived class generates hidden `virtual base pointers (vbptr)` to locate the single shared base subobject. Its structure is as follows:

```
class base {
public:
	int a{ 0 };
    int b{ 1 };
};

class base1 : public virtual  base {
public:
	base1() {
		a = 1;
	}
	virtual void print() {
		std::cout << "base 1" << std::endl;
	}
};


class base2 : public virtual base {	
public:
	base2() {
		a = 2;
	}

	virtual void print() {
		std::cout << "base 2" << std::endl;
	}
};

class child : public base1, public base2 {
private:
    int c { 10 };
public:
	virtual void print() {
		std::cout << "child: " << a << std::endl;
	}
};
```

Memory layout of `child obj`:

| location | member | member | member |
| --- | --- | --- | --- |
| obj | base1 | vbptr, point to child::base | --- |
| | | base1::vptr | pointer to child::print() |
| | base2 | vbptr, point to child::base | --- |
| | | base2::vptr | pointer to base2::print() |
| | base | a | --- |
| | | b | --- |
| | c | --- | --- |
