char array in c++ ends with null character \0
```
char Greeting[]="Hello World";
```

When you get char array from input, you have to use method cin:get().

```
char buf1[80];
cin >> buf1;
// input:Hello World
// buf1: Hello
// cin recognizes space as the end of char array

char buf2[80];
cin.get(buf2, 79);
// input:Hello World
// buf2: Hello World
```

# copying method

```
#include<string.h>
strcpy(char dst[], char src[]);
strncpy(char dst[], char src[], int length);
```
