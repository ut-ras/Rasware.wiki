# Control Flow and Loops

At some point, you'll probably get tired of only being able to use ```printf```. Now to make your program actually do things!

## If, Else If, Else
If, Else If, and Else statements are used according to the following pattern:
```c
if(x == 5) {
    do_something();
}
else if(x > 10) {
    do_something_else();
}
else {
    do_whatever();
}
```

Each ```else``` and ```else if``` statement should be associated with a previous if statement. If any code separates an ```else``` or ```else if``` from its associated ```if``` statement, the code will most likely not compile. For example,

```c
\\ Does not compile
int x = 0;
if(x > 5) {
    foo();
}
x += 1;       // ??????
else {
    bar();
}
```


