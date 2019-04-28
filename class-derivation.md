When class B is derived from base class A, it inherits all members and methods in A.
For example, a monkey is a kind of mammal. A lion is also a kind of mammal. As they are all mammals, they have the same features what mammals have in common. If you implement classes for a monkey and a lion respectively, you may define mammal first.
```
class mammal
{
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
 monkey();  // constructor
 ~monkey(); // destructor

 void PillBanana();
}

class lion : public mammal
{
 lion();  // constructor
 ~lion(); // destructor

 void Hunt();
}
```