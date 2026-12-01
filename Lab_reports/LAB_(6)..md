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

### Code
```cpp
#include <iostream>
using namespace std;

class Swap {
public:
    // call by value
    void byValue(int a, int b) {
        int temp = a;
        a = b;
        b = temp;
        cout << "Inside byValue: a = " << a << ", b = " << b << endl;
    }

    // call by reference (using reference variables)
    void byReference(int &a, int &b) {
        int temp = a;
        a = b;
        b = temp;
    }

    // call by address (using pointers)
    void byPointer(int *a, int *b) {
        int temp = *a;
        *a = *b;
        *b = temp;
    }
};

int main() {
    Swap s;
    int x, y;

    cout << "Enter two numbers: ";
    cin >> x >> y;

    cout << "\nBefore swap: x = " << x << ", y = " << y << endl;

    // 1. Call by value
    s.byValue(x, y);
    cout << "After byValue in main: x = " << x << ", y = " << y << endl;

    // 2. Call by reference
    s.byReference(x, y);
    cout << "After byReference in main: x = " << x << ", y = " << y << endl;

    // 3. Call by pointer
    s.byPointer(&x, &y);
    cout << "After byPointer in main: x = " << x << ", y = " << y << endl;

    return 0;
}
```

### Output

<img src="">

### Discussion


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
