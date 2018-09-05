## Indentation
Tabs shall be 4 characters wide.

cases in `switch` will be at the same indentation level as switch.
Example from Linux Kernel coding style

```c
	switch (suffix) {
	case 'G':
	case 'g':
	        mem <<= 30;
		break;
	case 'M':
	case 'm':
		mem <<= 20;
		break;
	case 'K':
	case 'k':
		mem <<= 10;
		/* fall through */
	default:
		break;
	}
```

## Line length

Lines shall be no more than 80 chars long, unless there is a really good reason to break this rule.

long function declarations should be written something like
```c
double score_diff(dataframe df, int *new_xy, int *old_xy, int new_npar,
                                int old_npar, double *fargs, int *iargs,
                                score_func score)
```

## Braces

Use braces with multi-line `if` statements, `for` loops and other control structures. 
for single lines statements, no braces is okay.
branches after an `if` statement or else `statement` should be on their own line.
For example, this is good
```c
if(is_condition(foo))
    /* do a thing*/
```
and this is bad
```c
if(is_condition(foo)) /* do a thing*/
```
`else` should always be on its on line, so do this

```c
if(foo) {
    /* stuff */
}    
else {
   /* other stuff */
}
```

I find `} else {` to be quite ugly
### Functions 
Functions braces are different than control structure braces or block braces. So, we use the following syntax for functions.
```c
void foo() 
{
 /* stuff */
}
```
## Comments
Use `/* comment */`, not `// comment`. This is C, after all. 
Generally comments should go on their own line, but _short_ ones can be done inline.

For multi-line comments (aka block comments) use

```c

/*
 * This is a block comment.
 * More detailed documentation goes in block comments 
 */

```
Do not do this any of these

```c
/* This is a block comment.
 * More detailed documentation goes in block comments */


/* This is a block comment.
 * More detailed documentation goes in block comments 
 */

/* 
 * This is a block comment.
 * More detailed documentation goes in block comments */
```

## Whitespace
Don't waste vertical white space.

## Naming
### local variables
### global
## `struct` and `typedef`

## Pointers

On this, I am conflicted.

```
int *x;

```
is preferred, as it follows the C principle that "declaration should reflect usage." (Obviously, This is sort of a failure, especially when it comes to function pointers).
On the other hand,
```c
int * x;
```
more clearly conveys that the type of `x` is a pointer to an integer, in my opinion. The reason I prefer `int *x` is that it saves a bit of whitespace and looks a bit cleaner to me. Perhaps I will change my opinion again.
 
## Declaration and Assignment.





## R's C interface