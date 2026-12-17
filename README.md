#include <stdio.h>

int main()
{
//Variable declaration
int n;

//read input
printf("Enter passitive integer: ");
scanf("%d", &n);

//check the condition
if (n % 2 == 0)
{
    printf("%d is Even number!");
}

else
{
    printf("%d is Odd number!");
}

return 0;
}
