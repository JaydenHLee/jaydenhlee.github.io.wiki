When class B is derived from base class A, it inherits all members and methods in A.
For example, a monkey is a kind of mammal. A lion is also a kind of mammal. As they are all mammals, they have the same features what mammals have in common. If you implement classes for a monkey and a lion respectively, you may define mammal first.
```
class mammal
{
public:
 mammal();  // constructor
 ~mammal(); // destructor

 unsigned int nVolumnBrain;
 unsigned int nVolumnHeart;
 unsignrd int nAge;
 void Breath();
 void Born();
 void Eat();
 void Die();
 void WalkOrCrawl();
 ...
}

class monkey : public mammal
{
public:
 monkey();  // constructor
 ~monkey(); // destructor

 void PillBanana();
}

class lion : public mammal
{
public:
 lion();  // constructor
 ~lion(); // destructor

 void Hunt();
}
```

# Public vs Private vs Protected

| Access modifier | Base class | Derived class |
| ---- | ---- | ---- |
|/3. public | public | public |
| private | access denied |
| protected | protected  |


| Access modifier | Base class | Derived class |
| ---- | ---- | ---- |
|/3. spans 3 rows | row a |
| row b |
| row c |