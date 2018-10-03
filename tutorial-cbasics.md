# What is C?

C is a programming language. This means that in order to run C code, you must first compile it into machine code (code made from 1s and 0s).

## Hello, World!

If you've never written a C program before, as is custom, follow this example:
```shell
touch hello.c
emacs hello.c    # or other text editor
```

In your text editor:
```c
#include <stdio.h>
int main() {
    printf("Hello World!\n");
}
```

Finally, compile and run:
```c
gcc hello.c
./a.out
```

## Parts of a C program

```c
/* This is a comment. Comments are ignored by the compiler. */
// This is also a comment.
/*
 * Comments made with "/*" can span multiple lines
 * like this.
 */

// Includes (this will be covered later)
#include <stdio.h>

// Main function
// All C programs must contain a 'int main' block
int main() {                     // Logical blocks in C are wrapped with curly braces
    printf("Hello World!\n");    // All C statements end with semicolons
                                 // The compiler will be very angry if you forget one
}
```