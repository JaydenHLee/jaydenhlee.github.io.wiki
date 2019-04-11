https://www.tutorialspoint.com/const-member-functions-in-cplusplus

The const member functions are the functions which are declared as constant in the program. The object called by these functions cannot be modified. It is recommended to use const keyword so that accidental changes to object are avoided.

```
int GetAge() const;

int GetAge()
{
   return nAge;
}
```

```
int GetAge() const;

int GetAge()
{
   return nAge++; // Error: method is const, so the member shouldn't be modified
}
```

