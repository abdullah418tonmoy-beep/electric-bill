//electricity bill

#include<stdio.h>

int main()
{
    int a,b;

    printf("Enter unit: ");
    scanf("%d", &a);


    if (a<=100)
    {
       b = a*5;
    }

       else if (a<= 200)
        {
           b= ((100*5)+((a-100) *8)) ;
        }


       else if (a >= 200)
        {

         b= ((100*5)+(100 *8)+((a-200) *10)) ;
        }

        if (a>=0)
        {
            printf("Total Electricity Bill = %d Taka\n", b);
        }


    return 0;
}
