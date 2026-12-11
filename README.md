# EX-NO-6-Pseudo-Random-Number

# AIM: 
Implementation of Pseudorandom Number Generation Using Standard library

# ALGORITHM:
Start the program and import the required libraries.
Seed the random number generator using the current time(i.e) rand(time(0));
Get the number of randon number to generate.
Pass the value for number of iterations and print the numbers.
End the program.

# PROGRAM:
```
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int main()
{
int n, i;
srand(time(0));
printf("Enter the number of random numbers to generate: ");
scanf("%d", &n);
printf("Pseudo-random numbers:\n");
for (i = 0; i < n; i++)
{
printf("%d\n", rand());
}
return 0;
}
```
# OUTPUT:
<img width="465" height="184" alt="image" src="https://github.com/user-attachments/assets/3e6a5232-37e1-40fa-94af-d9a9d73fc4e7" />

# RESULT:
Thus, the C program to generate pseudorandom numbers using the standard library
functions rand() and srand() was executed successfully
