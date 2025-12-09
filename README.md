## 101 (a)  Formulate the C code to read values of two variables and record the output of arithmetic operations such as addition,subtraction,division,modulus.                                  
~~~c

~~~ 
## 101 (b) Build the C program given the marks of a student, find whether he/she passes or fails and if he/she passes, output the grade achieved using ternary operator.(Marks above and equal 90 ‘A’ grade,Marks above and equal 80 ‘B’ grade,Marks above and equal 70 ‘C’ grade,Marks above and equal 60 ‘D’ grade,Marks above and equal 35 and less than 60 ‘E’ grade,Marks less than 35 ‘F’ grade) 
~~~c

~~~ 
## 102 (a) 1. Construct the C program to list all prime numbers between 1 to 20.                
~~~c
#include <stdio.h>

int main() { 
    int i, n, f;

    for(n = 2; n <= 20; n++) { 
        f = 0;
        for(i = 2; i <= n - 1; i++) {
            if(n % i == 0) {
                f = 1;
                break;
            }
        }
        if(f == 0)
            printf("Number %d is Prime.\n", n);
    }

    return 0;
}

~~~ 
## 102 (b)  2.Generate the C code to display the pattern below
~~~c
// Online C compiler to run C program online
#include <stdio.h>

int main() {
   
   int j,i,k;
   printf(" 0\n");
   for (i = 7; i >= 1; i--){
       for (j = i; j <= 7; j++) {
           printf(" %d",j);
       }
       printf(" 0");
       
       for (j = 7; j >= i; j--){
           printf(" %d",j);
       }
       printf("\n");
   }

    return 0;
}
~~~ 

## 103 (a) Write a C program to sequentially search an array for an element and print the number of times it is found.                                                                                               
~~~c

~~~ 
## 103 (b) Compose the C program to compare two string without using inbuilt string functions. 
~~~c

~~~ 
## 201 (a)Generate the C code to print the even or odd numbers in a given range using recursion.
~~~c

~~~ 

## 201 (b) Employ function pointers in C to swap two variables without using the third variable. 
~~~c

~~~ 

## 202 Design a C program nesting the employee’s address details like house number,street,city,pin,phone inside parent structure employee whose members are Id,name,department,salary and print the details.

~~~c

~~~ 

## 203 (a) Compose the C program to compute the area and perimeter of the rectangle and the area and circumference of the circle.                                                                                      

~~~c

~~~ 
## 203 (b) Implement a calculator in C using ternary operator.                                                       
~~~c

~~~ 
## 301 (a) Formulate the C code to list all the strong numbers between 1 to 145.                       
~~~c
#include <stdio.h>

// Function to calculate factorial
int factorial(int n) {
    int fact = 1;
    for (int i = 1; i <= n; i++)
        fact *= i;
    return fact;
}

int main() {
    int num, sum, temp, digit;

    printf("Strong numbers between 1 and 145 are:\n");

    for (num = 1; num <= 145; num++) {
        sum = 0;
        temp = num;

        while (temp > 0) {
            digit = temp % 10;
            sum += factorial(digit);
            temp /= 10;
        }

        if (sum == num)
            printf("%d ", num);
    }

    printf("\n");
    return 0;
}

~~~ 
## 301 (b) Write a C program to find the GCD of two numbers.            
~~~c
#include <stdio.h>

// Function to find GCD using Euclid's algorithm
int gcd(int a, int b) {
    if (b == 0)
        return a;
    return gcd(b, a % b);
}

int main() {
    int num1, num2;

    printf("Enter two numbers: ");
    scanf("%d %d", &num1, &num2);

    printf("GCD of %d and %d is %d\n", num1, num2, gcd(num1, num2));

    return 0;
}

~~~ 
## 302 (a) Generate the C program to replace even elements of the array with character ‘F’.    
~~~c
#include <stdio.h>

int main() {
    int n;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    int arr[n];

    printf("Enter %d elements:\n", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    printf("Modified array:\n");
    for (int i = 0; i < n; i++) {
        if (arr[i] % 2 == 0)
            printf("F ");
        else
            printf("%d ", arr[i]);
    }

    printf("\n");
    return 0;
}

~~~ 
## 302 (b) Develop the C program to insert an element into the array.                                                    
~~~c
#include <stdio.h>

int main() {
    int arr[100], n, pos, element;

    printf("Enter the number of elements in the array: ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    printf("Enter the position to insert (1 to %d): ", n + 1);
    scanf("%d", &pos);

    printf("Enter the element to insert: ");
    scanf("%d", &element);

    // Shift elements to the right
    for (int i = n; i >= pos; i--) {
        arr[i] = arr[i - 1];
    }

    // Insert the new element
    arr[pos - 1] = element;
    n++;  // Increase the size of the array

    printf("Array after insertion:\n");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");

    return 0;
}

~~~ 


