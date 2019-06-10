### Abstract class

A class contains at least one pure virtual function.
Abstract class is not complete class as definition of a function is skipped.
Abstract class cannot make an object.

### Pure virtual function

Virtual function without function definition.
Pure virtual function is declared for overriding.
Pure virtual function has "=0" at the end of declaration.

```
class Myclass {

public:
 virtual void Print() const = 0; // pure virtual function

 virtual ~Myclass{}; // virtual destructor
 // This will call another destructors in derived class

...
}
```