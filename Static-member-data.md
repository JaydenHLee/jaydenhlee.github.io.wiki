In general, data in an instance are not shared with other instances. Let's assume there are five instances for Cats. Then age and weight in Cat instance doesn't make an effect on the age and weight in other instance.

But static member variable is shared through all instances.

```
class Cat
{
public:
  Cat() {HowManyCats++;}
  virtual ~Cat() {HowManyCats--;}
  static int HowManyCats;
  ...
}

// initialize
int Cat::HowManyCats = 0;

...
```