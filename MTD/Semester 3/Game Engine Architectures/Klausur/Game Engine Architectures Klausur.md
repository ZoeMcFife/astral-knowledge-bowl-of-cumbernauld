#game_engine_architectures 

![[waffle2.png|342]]
# 1 - C++ Basics

> [!Quote]
> C++ is an insult to the human brain
> 
> \- Niklaus Wirth
## Advantages

- OOP
- Fast
- Compiles to machine code
- pointers
- low-level
## Applications

- OSs
- Large GUI Apps
- Browsers
- Embedded
- Compilers
- Databases
- Network devices
- Games
## Hello World

```c++
#include <iostream>

using namespace std;

int main()
{
	cout << "Hello World!\n";
}
```

- `#include` preprocessor directive to include header files
## Data Types

- int
- char
- bool
- float
- double
- void
- wchar_t

there’s more..
## Arrays

![[VRChat_2026-12-04_18-39-08.810_3840x2160.png|342]]

Arrays are boring..
### Ways to traverse an array

```c++
void arrays()
{
    int fields[3][3];
	
	// boring way
    for (int i = 0; i<3; i++)
        for (int j=0; j<3; j++)
            fields[i][j]=0;
	
	// fancy math way
    for(int i =0; i < 3*3; i++)
    {
        fields[i / 3][i % 3] = i;
    }
	
	// scary pointer way
    int* p = &fields[0][0];

    for (int i = 0; i < 3 * 3; i++)
    {
        *(p + i) = i;
    }
	
    for (int i = 0; i<3; i++)
        for (int j=0; j<3; j++)
            std::cout << fields[i][j] << std::endl;
}
```

### Size of arrays

```c++
int arr[10];

cout << sizeof(arr) / sizeof(int) << endl;
```

```
10
```

This only works with statically sized arrays.

### Char Arrays

```c++
char str[] = "Hiya faggots!";

char str2[] = { 'A', 'l', 'e', '\0' };
```

Strings in c++ are null terminated. If for some reason you make a string out of characters you gotta null terminate it manually.
## Strings

```c++
#include <string>
```

```c++
void strings()  
{  
    std::string str = "Hallo";  
    str = str + " Hagenberg";  
  
  
    std::cout << str << std::endl;  
    int i = str.length();  
  
    std::cout << i << std::endl;  
  
    int j = 0;  
    
    //iterate over the string and print it character per character  
    while(j < i)  
    {  
        std::cout << str[j] << "\t";  
        j++;  
    }  
  
    std::cout << std::endl;  
}
```
## References

- references point to existing objects
- `type&` declaration
- immutable, *as in you cannot change where the ref is pointing*

### Call by Reference

```c++
int countup(int x)
{
	return ++x;
}

int countupRef(int& x)
{
	return ++x;
}
```

doing

```c++
int rawr = 0;

int x3 = countupRef(rawr);
```

would also increment rawr. 

x3 would be getting the value one but not be a reference to rawr.

**Advantages**
- saves memory
- increases performance
- readable
**Disadvantages**
- parameter may be null
- multithreading may be problematic
## Pointers

![[minasoy2.png]]

Pointers store **memory addresses**.

- `type* name`
- memory address accessed by `&name`
- get the value with `*name`
- allocate memory with `new`
- free memory with `delete`
### Memory Leak

```c++
int main()
{
	int z = 0;
	
	int* pointer;
	pointer = new int;
	*pointer = 5;
	
	pointer = &z;
	
	cout << *pointer << endl;	
}
```

the 5 will get lost in memory..
### Arithmetic

```c++
void pointers()  
{  
    int* array;  
    int howmany=5;  
  
    array = new int[howmany];  
  
    for (int i = 0; i < howmany; i++)  
    {  
        *(array+i) = i;  
    }  
  
    // Task1: go through the array and print its elements  
    // (one per line) without using [];    

    for (int i = 0; i < 5; i++)  
    {  
        std::cout << *(array + i) << std::endl;  
    }  
  
	// Task2: without using the variable "howmany" in a loop!  
    const int* p = array;  
    const int* end = array + howmany;  // same as &array[howmany]
  
    while (p < end)  
    {  
        std::cout << *p << std::endl;  
        p++;  
    }  
  
    delete array;  
}
```

![[Pasted image 20261210110616.png|542]]
### String concat

```c++
// this does silly things  
char* concatStrings2(char* string1, char* string2)  
{  
    char* helper1 = string1;  
    char* helper2 = string2;  
  
    while (*(++helper1));  // goes to the end of string1 
    while (*(helper1++) = *(helper2++));  // writes beyord the string till helper2 reaches the end.
  
    return string1;  
}
```

![[mina drool.png|311]]
# 2- C++ Object Orientation

The slides yap about basic stuff
## Operator Overloading

```c++
type operator+(type left, type right);
```
## Inheritance

- public
- private
- protected

We have CONSTRUCTERS, DESTRUCTERS,
## Polymorphism

```c++
void function(Dog &d);
```

![[Pasted image 20261215114304.png]]

![[Pasted image 20261215114311.png]]

![[Pasted image 20261215114319.png]]

### Virtualness

- pure virtual 
	- pure virtual functions have no implementation
	- classes become abstract
	- no instantatiation
	- derived classed must implement virtual functions
- virtual
	- realized dynamic binding at runtime
	- polymorphsism→ proper function gets called
	- overridable
	- can all be implemented
	
![[Pasted image 20261215114553.png]]

![[Pasted image 20261215114610.png]]
## Inheritance

C++ supports multiple inheritane

Methods with overlapping names are not allowweed

![[Pasted image 20261215114820.png]]

yadadadadada basics
# 3 - Game Engine Components

## Physics Loop

![[Pasted image 20261216080541.png|282]]
## Game World

![[Pasted image 20261216081219.png|429]]

singleton 

## Events

![[Pasted image 20261216081545.png]]

![[Pasted image 20261216081823.png]]

## Input


# 4 - Game Evaluation Definition and Methods

# 5 - Design Process - Prototyping

# 6 - Evaluation