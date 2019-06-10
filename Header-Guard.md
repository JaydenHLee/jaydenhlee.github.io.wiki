If same identifiers are declared twice or more, the compiler generates an error.
If a header file is included several times in other files, the compiler also generates an error.

Header guard is used to resolve this problem.
```
#ifndef MATH_H 

#define MATH_H 
...
...
#endif
```

Simple header guard is supported in up-to-date compilers.
```
#pragma once
```
But this is not official C++.
