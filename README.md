# Program-3C
C module 3
EX NO-3)C)a C program to read n elements as input and check whether the first element is divisible by 3
DATE:19/10/25
NAME:JADE ADRINA J
REF NO:25017000
AIM:TO Create a C program to read n elements as input and check whether the first element is divisible by 3
ALGORITHM:
1)take n number of elements as input from the user.2)divide the first number by 3.3)print the number using printf() function if it is divisible.
PROGRAM:
```
#include<stdio.h>
int main()
{
    int n,i;
    scanf("%d",&n);
    int ar[n];
    for(i=0;i<n;i++){
        scanf("%d",&ar[i]);
    }
    if(ar[0]%3==0){
        printf("The first element %d is divisible by 3",ar[0]);
    }
    else
    {
        printf("The first element %d is not divisible by 3",ar[0]);
    }
    
}
```
OUTPUT:
<img width="1191" height="272" alt="Screenshot 2025-10-19 221936" src="https://github.com/user-attachments/assets/8ab18884-4c36-4db7-9708-8f6defee8dfb" />
RESULT:
thus,a C program to read n elements as input and check whether the first element is divisible by 3 has been successfully executed.
