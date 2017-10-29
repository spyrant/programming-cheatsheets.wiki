### Primitives
```c
char;   // 1 byte
int;    // 4 bytes
float;  // 4 bytes
double; // 8 bytes

/* char vs int*/
char a = 'A';
char b = 65;
a == b; // evaluates as true
printf("%c", a);       // A
printf("%d", a);       // 65
printf("%c", a + 2);   // c
printf("%d", a + 2);   // 67
printf("%d", (int) a); // 65
printf("%c", 65);      // A
 
```

### Strings
```c
str[] == *str; // true
/* The following 2 lines are equivalent */
while(str[i]) {};
while(str[i] != '/0') {};
```

### Arrays
```c
/* The following equivalence are true */
arr[] == *arr; // true in function parameters only
arr == &arr[0];
arr[1] == *(arr + 1);
&arr[1] == arr + 1;
```

### printf
```c
int a = 1, b = 2;
printf("%d %d", a, b); // 1 2
```

### Arithmetic shorthands
```c
a += b; // a = a + b
a /= b; // a = a / b
a *= b; // a = a * b
a %= b; // a = a % b
```

### Increment
```c
// ++x: x+=1, then do operation
// x++; do operation on x, then x+=1
int a=0;
printf("%d", a++); // 0
printf("%d", a);   // 1
printf("%d", ++a); // 2

int a=0;
return i++; // returns 0;
return ++i; // returns 1;

/* The following 2 ways to write for loops are equivalent */
for(a=0, a<n; a++) {}
for(a=0, a<n; ++a) {}
```

### Ternary operator
Useful for simple conditional assignments
```c
bool condition = true;
int ans = (condition)? 1 : 0; // 1
```
### Addressing
`int a = 1;`

| `x` | print `x` | print `x%p` |
| --- | --- | --- |
| `&a` | `0x1.ff884ff335900p+1020` | `ffbff884` |
| `&a+1` | `0x1.ff888ff335900p+1020` | `ffbff888` |

`double a = 1;`

| `x` | print `x` | print `x%p` |
| --- | --- | --- |
| `&a` | `0x1.ff7d0ff335900p+1020` | `ffbff7d0` |
| `&a+1` | `0x1.ff7d8ff335900p+1020` | `ffbff7d8` |

`float a[];`  
`a[4] == *(a + 4 * type_size);` where `4 * type_size` is taken care of by program