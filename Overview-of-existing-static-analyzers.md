## Unreachable code
Example program to test whether a static analyzer reports errors in unreachable code:
```c
#include <stdio.h>

int main () {
	int *a = NULL;

	if (0) {
		printf("%d\n", 5 / 0);
	}

	printf("%d\n", *a);
}
```
Results:
- Infer does *not* report `5 / 0`.
- Ikos does *not* report `5 / 0`.

## Sometimes unsafe
Example program:
```c
#include <stdio.h>

int main () {
	int a;
	if (scanf("%d", &a) == 1) {
		printf("%d\n", 256 / a);
	}
}
```
Results:
- Ikos reports *definite error*: 
```
test.c: In function 'main':
test.c:7:22: error: variable 'a' is uninitialized
                printf("%d\n", 256 / a);
                                   ^
test.c: In function 'main':
test.c:6:6: warning: ignored side effect of call to extern function '__isoc99_scanf'. Analysis might be unsound.
        if (scanf("%d", &a) == 1) {
            ^
```
- Infer reports *no issue found*.
