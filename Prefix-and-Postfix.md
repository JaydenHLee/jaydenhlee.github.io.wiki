```
int *a;
int *b;
*a++ = *b++;
```
> The value referenced by b is copied to the location referenced by a.
Reference index of b moves forward by 4 bytes.
Reference index of a moves forward by 4 bytes.

```
while( a & b )
{
 *a++ = *b++;
}
```

> While both a and b exist, all values in a are copied to b