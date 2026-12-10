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

## Sample Output
Example format (the values vary because the generator is seeded with the current time):
```text
Enter the number of random numbers: 5
Pseudo Random Numbers:
1804289383
846930886
1681692777
1714636915
1957747793
```

![Pseudorandom number generation sample output](images/output.svg)

> **Output image note:** The supplied PDF has an empty OUTPUT section. Random values are illustrative and will differ between runs.

## Result
Implementation of pseudorandom number generation using the standard library is successful.
