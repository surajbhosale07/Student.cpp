#include<iostream>
#include<string>
using namespace std ;

class student 
{
int roll-number;
string name;
float mark;

void input ()
{
cout<<"enter the roll-number"\n;
cin>>roll-no;
cout<<"enter the name"\n;
cin>>name;
cout<<"enter the mark "\n;
cin>>mark;
}
void display ()
{
cout<<"roll number of student "\n;
cout<<"name of student"\n;
cout<<"mark of student"\n;
}
int main()
{
student s;
s.input();
s.display();
return 0;
}  }
