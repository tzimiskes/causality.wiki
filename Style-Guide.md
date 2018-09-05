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
for single lines statements 
### Functions 
```c

void foo() 
{
 /* stuff */
}

No exceptions.