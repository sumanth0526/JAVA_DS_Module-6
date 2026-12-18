# EX3 Write a program to count the number of digits in an integer.
## DATE: 30.10.2026
## AIM:
To write a Java program to count the number of digits in an integer.

## Algorithm
1. Start the program.
2. Declare an integer variable n and count = 0.
3. Read the integer number n from the user.
4. If n is 0, then the count of digits is 1.
5. Otherwise, Repeat the steps while n is not equal to 0. Divide n by 10. Increment count by 1.
6. Display the value of count.
7. Stop the program.  

## Program:
```java
/*
Program to to count the number of digits in an integer
Developed by: POTHU SUMANTH
RegisterNumber: 212224240115
*/

import java.util.Scanner;

public class CountDigits {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int num, count = 0;

        System.out.print("Enter an integer: ");
        num = sc.nextInt();

        if (num == 0) {
            count = 1;
        } else {
            while (num != 0) {
                num = num / 10;
                count++;
            }
        }

        System.out.println("Number of digits: " + count);
        sc.close();
    }
}
```

## Output:

<img width="543" height="180" alt="513890139-2e4cd75f-cb9c-461e-a79c-e7dec98ff288" src="https://github.com/user-attachments/assets/22265ba4-888f-4a36-93e5-83ed8e8ccce0" />


## Result:
Thus, the Java program to to count the number of digits in an integer is implemented successfully.
