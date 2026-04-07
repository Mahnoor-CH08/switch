# switch
simple
#include<iostream>
using namespace std;
int main()
{
	int choice;
	cout<<"1.Add 2.Subtract\n";
	cin>>choice;
	switch(choice)
	{
		case 1:cout<<"Addition selected";
		break;
		case 2:cout<<"Subtraction selected";
		break;
		default: cout<<"Invalid";
	}
}
