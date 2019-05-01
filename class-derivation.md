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

<table>
<tr>
<td> Access modifier </td>
<td> Base class </td>
<td> Derived class </td>
</tr>
<tr>
<td rowspan=3> public </td>
<td> public </td>
<td> public </td>
</tr>
<tr>
<td> private </td>
<td> access denied </td>
</tr>
<tr>
<td> protected </td>
<td> protected </td>
</tr>
<tr>
<td rowspan=3> private </td>
<td> public </td>
<td> private </td>
</tr>
<tr>
<td> private </td>
<td> access denied </td>
</tr>
<tr>
<td> protected </td>
<td> private </td>
</tr>
<tr>
<td rowspan=3> protected </td>
<td> public  </td>
<td> protected </td>
</tr>
<tr>
<td> private </td>
<td> access denied </td>
</tr>
<tr>
<td> protected </td>
<td> protected </td>
</tr>
</table>

Public members in base class are accessed in the derived class. But private members in base class are denied to access. When class is derived by using "protected", public members become protected.

```
class Base {
private:
 int a;
public:
 int b;
protected:
 int c;
};

class Derived_1 : public Base {
public:
 Derived_1(int a_, int b_, int c_) {
    a = a_; // error - private
    b = b_;
    c = c_;
 }
};

class Derived_2 : protected Base {
public:
 Derived_2(int a_, int b_, int c_) {
    a = a_; // error - access to private member
    b = b_;
    c = c_;
 }
};

int main() {
 Derived_1 A = Derived_1(1,2,3);
 A.a; // error - access to private member
 A.b; // OK - public
 A.c; // error - access to protected member

 Derived_2 B = Derived_2(1,2,3);
 B.a; // error - access to private member
 B.b; // error - access to protected member
 B.c; // error - access to protected member
 
 return 0;
}
```