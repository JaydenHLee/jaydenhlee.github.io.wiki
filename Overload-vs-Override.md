# Overload
By function overloading, we can define multiple functions with same function name.
For example, 
```
void func(int a);
void func(int a, int b);
void func(float f);

void func(int a) {
 cout << a;
}

void func(int a, int b) {
 cout << a + b;
}

void func(float f) {
 cout << f;
}
```
Depending on the parameters of function, the compiler determine which function to call


# Override
Function overriding is used to re-define function in derived class from base class
```
class BaseClass 
{ 
public: 
    virtual void Display() 
    { 
        cout << "\nThis is Display() method"
                " of BaseClass"; 
    } 
    void Show() 
    { 
        cout << "\nThis is Show() method "
               "of BaseClass"; 
    } 
}; 
  
class DerivedClass : public BaseClass 
{ 
public: 
    // Overriding method - new working of 
    // base class's display method 
    void Display() 
    { 
        cout << "\nThis is Display() method"
               " of DerivedClass"; 
    } 
}; 
```
When you call Display(), the function to call is determined by its class.
When you call Show(), always the function in BaseClass is called.



# Function Overloading VS Function Overriding

https://www.geeksforgeeks.org/function-overloading-vs-function-overriding-in-cpp/

1. Inheritance: Overriding of functions occurs when one class is inherited from another class. Overloading can occur without inheritance.

2. Function Signature: Overloaded functions must differ in function signature ie either number of parameters or type of parameters should differ. In overriding, function signatures must be same.

3. Scope of functions: Overridden functions are in different scopes; whereas overloaded functions are in same scope.

4. Behavior of functions: Overriding is needed when derived class function has to do some added or different job than the base class function. Overloading is used to have same name functions which behave differently depending upon parameters passed to them.