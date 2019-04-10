Integer

| Type  | Size | Value |
| ---- | ---- | ---- |
| int | 4 bytes | -2,147,483,648 ~ 2,147,483,647 |
| unsigned int | 4 bytes | 0 ~ 4,294,967,295 |
| short int  | 2 bytes  | -32,768 ~ 32,767 |
| unsigned short int | 2 bytes | 0 ~ 65,535 |

Character

| Type  | Size | Value |
| ---- | ---- | ---- |
| char | 1 byte | -128 ~ 127 (256 character values) |
| wchar_t | 2 bytes | for Unicode |

```
char c = 129; // 10000001 It is 2's compliment of 127
printf("c = %d", c); // It will print -127
```

wchar_t 

Floating point

| Type  | Size | Value |
| ---- | ---- | ---- |
| float | 4 bytes | 1.2e-38 ~ 3.4e38 |
| double | 8 bytes | 2.2e-308 ~ 1.8e308 |

Initialization

https://herbsutter.com/2013/05/09/gotw-1-solution/
https://akrzemi1.wordpress.com/2013/06/05/intuitive-interface-part-i/

From C++11 we can initialize as follows:
```
int n1 = 20;
int n2 = { 20 };
int n3{ 20 };
int n4( 20 );
int n5 = { }; // n5 becomes 0
int n6{ }; // n6 becomes 0
```

Both n3 and n4 are direct initialization.
First, n3 is unambiguous and avoids the vexing parse.
n4 can be a function declaration, whereas n3 is never a function declaration.
Second, n3 is safer because it does not allow narrowing (a.k.a. "lossy") conversions
```
int i1( 12.345 ); // OK: toss .345, i1 becomes 12
int i2{ 12.345 }; // Error: would be lossy implicit narrowing
```