Let swap two integer variables

```
int x{5};
int y{10};
```

# Swap function using pointer

```
swap(&x, &y);

void swap(int *px, int *py)
{
  int temp = *px;
  *px = *py;
  *py = temp;
}
```

# Swap function using reference

```
swap(x, y)

void swap(&x, &y)
{
  int temp = x;
  x = y;
  y = temp;
}
```

# Swap without additional variable
```
x = x + y; // x = 5 + 10 = 15
y = x - y; // y = 15 - 10 = 5
x = x - y; // x = 15 - 5 = 10
```