C++ Calculator
Advanced Scientific Calculator

## Description

The Advanced Calculator is a menu-driven application developed using C++ programming language. It performs various mathematical operations quickly and accurately.
This project is designed to perform basic arithmetic operations as well as advanced mathematical calculations. It provides a simple, user-friendly interface through which users can select operations and enter numbers.

## Features


Addition – Adds two numbers.
Subtraction – Subtracts one number from another.
Multiplication – Multiplies two numbers.
Division – Divides one number by another.
Modulus – Finds the remainder.
Square – Calculates the square of a number.
Square Root – Finds the square root.
Power – Calculates the power of a number.
Percentage – Calculates percentage.
Cube – Calculates the cube of a number.
Cube Root – Finds the cube root.
Absolute Value – Returns the non-negative magnitude of a number.
Maximum – Finds the largest of two numbers.
Minimum – Finds the smallest of two numbers.
## How to Run
1. Compile the program using g++
2. Run the executable file

## Author
VetriSelvan

#include <iostream>
#include <cmath>
#include <algorithm>
#include <cstdlib>
using namespace std;

int main()
{
    int choice;
    double a, b;

    do
    {
        cout << "\n================================";
        cout << "\n      ADVANCED CALCULATOR";
        cout << "\n================================";

        cout << "\n1. Addition";
        cout << "\n2. Subtraction";
        cout << "\n3. Multiplication";
        cout << "\n4. Division";
        cout << "\n5. Modulus";
        cout << "\n6. Square";
        cout << "\n7. Square Root";
        cout << "\n8. Power";
        cout << "\n9. Percentage";
        cout << "\n10. Cube";
        cout << "\n11. Cube Root";
        cout << "\n12. Absolute Value";
        cout << "\n13. Maximum Number";
        cout << "\n14. Minimum Number";
        cout << "\n0. Exit";

        cout << "\n\nEnter your choice: ";
        cin >> choice;

        if ((choice >= 1 && choice <= 5) ||
            choice == 8 || choice == 9 ||
            choice == 13 || choice == 14)
        {
            cout << "Enter two numbers: ";
            cin >> a >> b;
        }

        switch (choice)
        {
            case 1:
                cout << "Addition = " << a + b;
                break;

            case 2:
                cout << "Subtraction = " << a - b;
                break;

            case 3:
                cout << "Multiplication = " << a * b;
                break;

            case 4:
                if (b != 0)
                    cout << "Division = " << a / b;
                else
                    cout << "Error! Division by zero.";
                break;

            case 5:
                if (b != 0)
                    cout << "Modulus = " << fmod(a, b);
                else
                    cout << "Error! Cannot divide by zero.";
                break;

            case 6:
                cout << "Enter a number: ";
                cin >> a;
                cout << "Square = " << a * a;
                break;

            case 7:
                cout << "Enter a number: ";
                cin >> a;

                if (a >= 0)
                    cout << "Square Root = " << sqrt(a);
                else
                    cout << "Invalid number!";
                break;

            case 8:
                cout << "Power = " << pow(a, b);
                break;

            case 9:
                if (b != 0)
                    cout << "Percentage = "
                         << (a / b) * 100 << "%";
                else
                    cout << "Invalid total!";
                break;

            case 10:
                cout << "Enter a number: ";
                cin >> a;
                cout << "Cube = " << a * a * a;
                break;

            case 11:
                cout << "Enter a number: ";
                cin >> a;
                cout << "Cube Root = " << cbrt(a);
                break;

            case 12:
                cout << "Enter a number: ";
                cin >> a;
                cout << "Absolute Value = " << abs(a);
                break;

            case 13:
                cout << "Maximum Number = " << max(a, b);
                break;

            case 14:
                cout << "Minimum Number = " << min(a, b);
                break;

            case 0:
                cout << "Thank you for using Calculator!";
                break;

            default:
                cout << "Invalid choice! Try again.";
        }

        cout << "\n";

    } while (choice != 0);

    return 0;
}
