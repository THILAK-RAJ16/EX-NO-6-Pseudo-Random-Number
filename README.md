# Experiment 6: Pseudorandom Number Generation

**Date:** 17-11-2026  
**Language:** C

## Aim
Implementation of pseudorandom number generation using the standard library.

## Algorithm
1. Start the program and include the required standard libraries.
2. Seed the random number generator using the current time with `srand(time(0))`.
3. Read how many random numbers to generate.
4. Generate and print the requested number of values using `rand()`.
5. End the program.

## Program
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main()
{
    int n, i;
    srand(time(0));
    printf("Enter the number of random numbers: ");
    scanf("%d", &n);

    printf("Pseudo Random Numbers:\n");
    for(i = 0; i < n; i++)
    {
        printf("%d\n", rand());
    }

    return 0;
}
```

## Output

![Pseudorandom Number output](images/output.svg)

## Result
## Result
Implementation of pseudorandom number generation using the standard library is successful.
