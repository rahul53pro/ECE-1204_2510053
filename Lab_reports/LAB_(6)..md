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
10. [Problem-101](#problem-10)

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
class triangle
{
private:
    float s1, s2, s3;
public:
    void getSides()
    {
        cout << "Enter three sides: ";
        cin >> s1 >> s2 >> s3;
    }
    void checkTriangle()
    {
        if (s1 == s2 && s2 == s3)
        {
            cout << "The triangle is Equilateral." << endl;
        }
        else if (s1 == s2 || s2 == s3 || s1 == s3)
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
    triangle t1;
    t1.getSides();
    t1.checkTriangle();
    return 0;
}
```

### Output

<img src="">

### Discussion


---

## Problem-03
**Problem Statement:** 

**Status:** 

### Code
```cpp

```

### Output

<img src="">

### Discussion


---

## Problem-04
**Problem Statement:** 

**Status:** 

### Code
```cpp

```

### Output

<img src="">

### Discussion


---

## Problem-05
**Problem Statement:** 

**Status:** 

### Code
```cpp

```

### Output

<img src="">

### Discussion


---
