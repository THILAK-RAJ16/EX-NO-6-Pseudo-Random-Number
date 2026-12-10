# EX6

```text
EX-NO-6-Pseudo-Random-Number
NAME:THILAK RAJ . P(212224040353)
DATE:17/11/2026
AIM:
Implementation of Pseudorandom Number Generation Using Standard library
ALGORITHM:
Start the program and import the required libraries. Seed the random number generator using the current time (i.e.) rand(time(0)); Get the number of random numbers to generate. Pass the value for number of iterations and print the numbers. End the program.
PROGRAM:
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int main()
{
int n, i;
srand(time(0));
printf("Enter the number of random numbers: ");
scanf("%d", &n);
printf("Pseudo Random Numbers:\\n");
for(i = 0; i < n; i++)
{
printf("%d\\n", rand());
}
return 0;
}
OUTPUT:
RESULT:
Implementation of Pseudorandom Number Generation Using Standard library is successful.
```

## Sample output

![Sample output](images/output.svg)

*Illustrative sample run; the supplied PDF did not include an output screenshot.*
