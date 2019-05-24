
# Coding conventions
Coding conventions for the [T easy](https://github.com/bereng-a/CAu_ICT_2019) project.

| **Contents** |
| -------- |
| [1. Summary](#summary) |
| [2.   Compilation](#Compilation) |
| [2.1. GCC / Clang](#GCC/Clang) |
| [2.2. MSVC](#MSVC) |
| [3. Style](#Style) |
| [3.1. Naming](#Naming) |
| [3.2. C++ Files](#C++Files) |
| [3.3. Comments](#Comments) |
| [3.4. Line length](#Linelength)|
| [3.5. Indentation](#Indentation)|
| [4. Memory](#Memory) |
| [4.1 Memory management](#MemoryManagement) |
| [5. Miscellaneous](#Miscellaneous) |
| [6. See also](#See also) |
| [7. External links](#External links) |

## Summary <a name="summary"></a>
The following coding convention must be respected for Escape-IA project.
Its goal is to have a uniform way to code in order to **read**, **review**, **debug** programs more quickly.

>>>
This coding convention is the first version.

Don't hesitate to submit an issue in order to modify and improve our work.
>>>

## Compilation <a name="Compilation"></a>

For the project we use **C++ 17**, don't hesitate to use some new features.

### GCC / Clang <a name="GCC/Clang"></a>

Compile with these flags and solve the warnings if there are any :

```
-Wall -Wextra -Wshadow -Wnon-virtual-dtor
```

### MSVC <a name="MSVC"></a>

This flag must be enabled :

```
/W4
```

## Style <a name="Style"></a>

Style guidelines are not overly strict.
The important thing is that code is clear and readable with an appropriate amount of whitespace and reasonable length lines.

### Naming <a name="Naming"></a>

- Use descriptive names, and be consistent in the style.
Respect the **camelCase** style. 

- Types start with capitals : ```MyClass```.

- Functions and variables start with lower case : ```myMethod```.

- Constants with global scope (static, define) are all capital: ```const int PI = 3.14159265358979323;```.

- Name private data with a ```_``` prefix to distinguish it from public data.
> Anyway, you DON'T have public data, do you ?

Example: 
```c++
class MyClass
{

private:
  int _data;

public:
  MyClass(int data) : _data(data) {}
  
  int getData() const
  {
    return _data;
  }
  
};
```

### C++ Files <a name="C++Files"></a>

Name your C++ source files with ```.cpp``` extension and your C++ header files with ```.hpp```.


Header files must contain a distinctly named include guard to avoid problems
with including the same header multiple times or conflicting
with other headers from other projects.

```c++
#ifndef MYPROJECT_MYCLASS_HPP
#define MYPROEJCT_MYCLASS_HPP

namespace MyProject
{
    class MyClass
    {
        // Some code
    };
}

#endif
```

### Comments <a name="Comments"></a>

- Comment blocks should use ```//```. Use ```/* */``` for debugging purpose. 

### Indentation <a name="Indentation"></a>

- 4 spaces needed.

```c++
// Good Idea
int myFunction(bool b)
{
    if (b)
    {
        // do something
    }
}
```
 
### Line length <a name="Line Lenght"></a>

Keep lines a reasonable length. 

Ideally under or equals to **80 columns**. 
> "Ideally" because it's not a murder to have one extra column...

```c++
// Bad Idea
// hard to follow
if (x && y && myFunctionThatReturnsBool() && caseNumber3 && (15 > 12 || 2 < 3))
{
    // Some code
}

// Good Idea
// Logical grouping, easier to read
if (x && y && myFunctionThatReturnsBool() 
    && caseNumber3 
    && (15 > 12 || 2 < 3))
{
    // Some code 
}
```

## Memory <a name="Memory"></a>

### Memory management <a name="MemoryManagement"></a>

In your programs, use [smart pointers](http://fr.cppreference.com/w/cpp/memory) to manage your allocations.
Make sure your use of ```new``` and ```delete``` is legit. It's probably not.

- **unique_ptr** 

> this should be your "default" pointer type

- **shared_ptr** 

> think carefully before using it

- **weak_ptr**

By the way forget about ```NULL```. It is 21st century use ```nullptr```.
	
## Miscellaneous <a name="Miscellaneous"></a>

- Use ```""``` For Including Local Files.
- Initialize Member Variables with the member **initializer list**.
- Always use namespaces.

 
## See also <a name="See also"></a>
[Testing]()

## External links <a name="External links"></a>
* Inspired by - [C++ Coding Standards](https://gist.github.com/lefticus/10191322)
* Basically - [C++ Reference](http://fr.cppreference.com/w/cpp)
