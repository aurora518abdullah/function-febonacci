#include<stdio.h>


void febo(int n)
{
   int n1=0,n2=1,next;
   for(int i=1;i<=n;i++)
   {
   printf("%d ",n1);
   next=n1+n2;
   n1=n2;
   n2=next;
   }

   return ;
}

int main()
{
    int n;
    printf("enter the terms: ");
    scanf("%d", &n);
    febo(n);


    return 0;
}
