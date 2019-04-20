When a class B is derived from base class A, it inherits all members and methods in A.
For example, a monkey is a kind of mammal. A lion is also a kind of mammal. As they are all mammals, they have the same features what mammals have in common. If you implement classes for a monkey and a lion respectively, you may define mammal first.
```
class mammal
{
 int nLegs
 int nHeart
}

class monkey : public mammal
{
}

class lion : public mammal
{
}
```