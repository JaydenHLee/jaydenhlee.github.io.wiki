C++ allows polymorphism, for example, object in derived class can be assigned to the base class' pointer.

```
#include <iostream.h>

class Mammal
{
public:
	Mammal():itsAge(1) {}
	~Mammal() {}
	void Move() const { cout << "Mammal moves one step\n";}
	virtual void Speak() const { cout << "Mammal speak!\n"; }
protected:
	int itsAge;
};

class Dog : public Mammal
{
public:
	Dog() {}
	~Dog() {}
	void WagTail() {...}
	void Move() const { cout << "Dog moves five step\n";}
	void Speak() const { cout << "Woof!\n"; }
}

int main()
{
	Mammal *pDog = new Dog;
	pDog->Move();
	pDog->Speak();

	return 0;
}
```

Result
```
Mammal moves one step
Woof!
```

Pure Virtual Function(Method)

A virtual function becomes pure virtual function by initializing the function as zero.

```
virtual void Draw()=0;
```

Putting pure virtual functions implies as follows.

1. Do not make object for this class, but derive classed only
2. Use pure virtual functions by overriding