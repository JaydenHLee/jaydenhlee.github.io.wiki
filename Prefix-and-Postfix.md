```
int *a;
int *b;
*a++ = *b++;
```

The value referenced by b is copied to the location referenced by a

```
while( a & b )
{
 *a++ = *b++;
}
```

While both a and b exist, all values in a are copied to b