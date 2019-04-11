https://en.m.wikipedia.org/wiki/Inline_function

Insert function code at the address of each function call.

```
static inline void swap(int *m, int *n)
{
  int temp = *m;
  *m = *n;
  *n = temp;
}
```

Then a swap function call

```
swap(&x, &y);
```

becomes

```
int temp = x;
x = y;
y = temp;
```

Pros

Reduce overhead by function call

Enables more complex implementation whereas Macro function(#define) is not

Cons

Compiler may ignore inline function if it seems unnessesary