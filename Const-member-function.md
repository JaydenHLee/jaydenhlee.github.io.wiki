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

Using "mutable" keyword enables modifying variable.

```
class MyClass
{
private:
   mutable int m_cache;
...
};
```

Using pointer variable also enables modification.

```
struct CacheData
{
  int cache;
};

class MyClass
{
  private:
    CacheData * m_pCache;
  public:
    MyClass();
    ~MyClass();
    int GetData() const;
};

int MyClass::GetData() const
{
  m_pCache->cache = 10; // OK
  return m_pCache->cache;
}
```
