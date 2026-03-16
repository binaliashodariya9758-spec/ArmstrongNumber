#include <iostream>
using namespace std;

int main()
{
    int n,rem,sum=0,t;
    
    cout<<"Enter n:";
    cin>>n;
    
    t=n;
    
    while(n>0)
    {
        rem=n%10;
        sum=sum+rem*rem*rem;
        n=n/10;
    }
    
    if(t==sum)
    {
        cout<<"\nTrue";
    }
    else
    {
        cout<<"\nFalse";
    }
    
    return 0;
}
