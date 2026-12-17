#include <iostream>
using namespace std;
int main(){
     cout <<"SIMPLE CALCULATOR" << endl;
int num1;
int num2;
double sum;
double multi;
double divide;
double sub;
int choice;
cout <<"Select the operation you want to perform: " << endl;
cout <<"1. Addition" << endl;
cout <<"2. Multiplication" << endl;
cout <<"3. Division" << endl;
cout <<"4. Subtraction" << endl;
cout <<"5.Find the Multiplication Table of a number" << endl;
cin >> choice;

switch(choice){
    case 1:
        cout <<"Enter two numbers: " << endl;
        cin >> num1 >> num2;
        sum = num1 + num2;
        cout <<"The sum is: " << sum << endl;
        break;
    case 2:
        cout <<"Enter two numbers: " << endl;
        cin >> num1 >> num2;
        multi = num1 * num2;
        cout <<"The product is: " << multi << endl;
        break;
    case 3:
        cout <<"Enter two numbers: " << endl;
        cin >> num1 >> num2;
        divide = num1 / num2;
        cout <<"The quotient is: " << divide << endl;
        break;
    case 4:
        cout <<"Enter two numbers: " << endl;
        cin >> num1 >> num2;
        sub = num1 - num2;
        cout <<"The difference is: " << sub << endl;
        break;
    case 5:
        cout <<"Enter a number: " << endl;
        cin >> num1;
        cout <<"Multiplication Table of " << num1 << ":" << endl;
        for(int i = 1; i <= 12; ++i){
            cout << num1 << " x " << i << " = " << num1 * i << endl;
        }
        break;
    default:
        cout <<"Invalid choice!" << endl;
}


    return 0;
}
