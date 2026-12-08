# Lab XX: 

| | |
| :--- | :--- |
| **Course** | ECE 1204 – Object Oriented Programming Sessional |
| **Lab Workout** | |
| **Submission Date** | |

---

## Table of Contents
1. [Problem-01](#problem-01)
2. [Problem-02](#problem-02)
3. [Problem-03](#problem-03)
4. [Problem-04](#problem-04)
5. [Problem-05](#problem-05)
6. [Problem-06](#problem-06)
7. [Problem-07](#problem-07)
8. [Problem-08](#problem-08)
9. [Problem-09](#problem-09)
10. [Problem-10](#problem-10)

---

## Problem-01
**Problem Statement:** Swap two numbers using by reference, call by reference and call by value.

**Status:** Done
### Call by value :  
### Code
```cpp
#include <iostream>
using namespace std;
class Myclass
{
public:
    void swapping(int x, int y)
    {
        int temp;
        temp = x;
        x = y;
        y = temp;
        cout << "Inside function swapping : " << "x = " << x << " and " << "y = " << y << endl;
    }
};
int main()
{
    Myclass OBJ;
    int x = 10, y = 20;
    OBJ.swapping(x, y);
    cout << "After the function ends : " << "x = " << x << " and " << "y = " << y << endl;
    return 0;
}
```

### Output

<img src="https://github.com/rahul53pro/ECE-1204_2510053/blob/main/Outputs/LAB-6/Screenshot%202026-12-09%20030158.png">

### Discussion
Call by value is a method of passing arguments to a function in which copies of the actual arguments are passed to the function. Changes made to the formal parameters do not affect the original variables.

### Call by reference :

### Code :
```cpp
#include <iostream>
using namespace std;
class Myclass
{
public:
    void swapping(int &x, int &y)
    {
        int temp;
        temp = x;
        x = y;
        y = temp;
        cout << "Inside function swapping : " << "x = " << x << " and " << "y = " << y << endl;
    }
};
int main()
{
    Myclass OBJ;
    int x = 10, y = 20;
    OBJ.swapping(x, y);
    cout << "After the function ends : " << "x = " << x << " and " << "y = " << y << endl;
    return 0;
}
```
### Output
<img src="https://github.com/rahul53pro/ECE-1204_2510053/blob/main/Outputs/LAB-6/Screenshot%202026-12-09%20030650.png">

### Discussion
Changes made to the formal parameters directly affect the original variables.

---

## Problem-02
**Problem Statement:** Write a C++ program to create a class called triangle that has private member variables for the lengths of its three sides. Implement member functions to determine if the triangle is equilateral, isosceles, or scalene.

**Status:** 

### Code
```cpp
#include <iostream>
using namespace std;
class Triangle
{
private:
    float x, y, z;
public:
    Triangle(int a, int b, int c)
    {
        x = a;
        y = b;
        z = c;
    }
    void checkTriangle()
    {
        if (x == y && x == z)
        {
            cout << "The triangle is Equilateral." << endl;
        }
        else if (x == y || y == z || z == x)
        {
            cout << "The triangle is Isosceles." << endl;
        }
        else
        {
            cout << "The triangle is Scalene." << endl;
        }
    }
};

int main()
{
    Triangle T(4,5,5);
    T.checkTriangle();
    return 0;
}
```

### Output

<img src="https://github.com/rahul53pro/ECE-1204_2510053/blob/main/Outputs/LAB-6/Screenshot%202026-12-09%20032201.png">

### Discussion
Equilateral Triangle : All three sides are equal.
Isosceles Triangle : Any two sides are equal.
Scalene Triangle : All three sides are different.

---

## Problem-03
**Problem Statement:** 
Dynamic Memory Allocation of Basic Data Types Using new and delete (int, float, long, char).
**Status:** 

### Code
```cpp

#include <iostream>
using namespace std;

int main()
{
    int *a = new int;
    float *b = new float;
    long *c = new long;
    char *d = new char;

    *a = 100;
    *b = 25.5;
    *c = 123456789L;
    *d = 'A';

    cout << "Integer value: " << *a << endl;
    cout << "Float value: " << *b << endl;
    cout << "Long value: " << *c << endl;
    cout << "Character value: " << *d << endl;

    delete a;
    delete b;
    delete c;
    delete d;

    return 0;
}
```

### Output

<img src="https://github.com/rahul53pro/ECE-1204_2510053/blob/main/Outputs/LAB-6/Screenshot%202026-12-09%20033338.png">

### Discussion
Dynamic memory allocation is the process of allocating memory to variables or objects during program execution (runtime), rather than allocating memory at compile time.

---

## Problem-04
**Problem Statement:** 
Dynamic Memory Allocation and Initialization (using constructor) of a Variable Using new.
**Status:** 

### Code
```cpp
#include <iostream>
using namespace std;
class MyClass
{
private:
    int x;
public:
    MyClass(int a)
    {
        x = a;
    }
    void display()
    {
        cout << "Value of x = " << x << endl;
    }
};
int main()
{
    MyClass *ptr = new MyClass(100);
    ptr->display();
    delete ptr;
    return 0;
}
```

### Output

<img src="https://github.com/rahul53pro/ECE-1204_2510053/blob/main/Outputs/LAB-6/Screenshot%202026-12-09%20042311.png">

### Discussion
A constructor is a special member function of a class that is automatically called when an object is created. When we use new with a class, the constructor is automatically invoked to initialize the dynamically allocated object.
Important concepts:
- new – Allocates memory dynamically.
- Constructor – Initializes the object.
- Pointer – Stores the address of the allocated memory.
- delete – Releases the allocated memory.

---

## Problem-05
**Problem Statement:** 
Dynamic Memory Allocation and Initialization(using constructor) of an Object Using new.
**Status:** 

### Code
```cpp
#include <iostream>
using namespace std;
class MyClass
{
private:
    int x, y;
public:
    MyClass(int a, int b)
    {
        x = a;
        y = b;
    }
    void display()
    {
        cout << "Value of x = " << x << endl;
        cout << "Value of y = " << y << endl;
    }
};
int main()
{
    MyClass *ptr = new MyClass(10, 20);
    ptr->display();
    delete ptr;
    return 0;
}
```

### Output

<img src="https://github.com/rahul53pro/ECE-1204_2510053/blob/main/Outputs/LAB-6/Screenshot%202026-12-09%20043441.png">

### Discussion

## Problem-06
**Problem Statement:** 
Dynamic Memory Allocation of an Array Using new[] and delete[].
**Status:** 

### Code
```cpp
#include <iostream>
using namespace std;
int main()
{
    int n;
    cout << "Size of the array : ";
    cin >> n;
    int *arr = new int[n];
    cout << "Enter " << n << " elements : ";

    for (int i = 0; i < n; i++)
    {
        cin >> arr[i];
    }
    cout << "Elements are : ";

    for (int i = 0; i < n; i++)
    {
        cout << arr[i] << " ";
    }
    cout << endl;
    delete[] arr;
    return 0;
}
```

### Output

<img src="https://github.com/rahul53pro/ECE-1204_2510053/blob/main/Outputs/LAB-6/Screenshot%202026-12-09%20044253.png">

### Discussion
Here:
- int represents the data type.
- *arr declares an integer pointer.
- new[] allocates memory for an array.
- [5] specifies the number of elements.
- The delete[] operator releases the entire dynamically allocated array memory.

---

## Problem-07
**Problem Statement:** 
Dynamic Memory Allocation of an Array of Objects Using new[] and delete[].
**Status:** 

### Code
```cpp
#include <iostream>
using namespace std;
class Student
{
private:
    int id;
public:
    Student()
    {
        id = 0;
    }
    void getData()
    {
        cout << "Enter student ID: ";
        cin >> id;
    }
    void display()
    {
        cout << "Student ID: " << id << endl;
    }
};
int main()
{
    int n;
    cout << "Number of students: ";
    cin >> n;
    Student *ptr = new Student[n];
    
    for (int i = 0; i < n; i++)
    {
        ptr[i].getData();
    }
    cout << "\nStudent Information:\n";

    for (int i = 0; i < n; i++)
    {
        ptr[i].display();
    }
    
    delete[] ptr;
    return 0;
}
```

### Output

<img src="https://github.com/rahul53pro/ECE-1204_2510053/blob/main/Outputs/LAB-6/Screenshot%202026-12-09%20045427.png">

### Discussion

---

## Problem-08
**Problem Statement:** 
Demonstration of Constructors and Destructors in Dynamically Allocated Objects.
**Status:** 

### Code
```cpp

```

### Output

<img src="">

### Discussion

---

## Problem-09
**Problem Statement:** 
Dynamic Memory Allocation of Strings Using new and delete.
**Status:** 

### Code
```cpp

```

### Output

<img src="">

### Discussion

---

## Problem-10
**Problem Statement:** 
10.Write a C++ program to dynamically allocate memory for storing students' marks using new, calculate the average marks, and release the memory using delete[].
**Status:** 

### Code
```cpp

```

### Output

<img src="">

### Discussion

---
