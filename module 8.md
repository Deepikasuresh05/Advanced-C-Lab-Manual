## EXP NO:6 C  Program PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER
### Aim:
To write a C Program print the lowercase English word corresponding to the number
### Algorithm:
1.	Start
- Initialize an integer variable n.
2.	Input Validation
3.	Switch Statement cases.
-	Case 5: Print "seventy one"
-	Case 6: Print "seventy two"
-	Case 13: Print "seventy three"
-	...
-	Case 13: Print "seventy nine"
-	Default: Print "Greater than 13"
4.	Exit the ### Program.
 
### Program:
 
``` 
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    if (n >= 71 && n <= 79) {
        switch (n) {
            case 71: printf("seventy one\n"); break;
            case 72: printf("seventy two\n"); break;
            case 73: printf("seventy three\n"); break;
            case 74: printf("seventy four\n"); break;
            case 75: printf("seventy five\n"); break;
            case 76: printf("seventy six\n"); break;
            case 77: printf("seventy seven\n"); break;
            case 78: printf("seventy eight\n"); break;
            case 79: printf("seventy nine\n"); break;
        }
    } 
    else if (n > 79) {
        printf("Greater than 79\n");
    }

    return 0;
}

```

### Output:

<img width="556" height="231" alt="image" src="https://github.com/user-attachments/assets/8764fc4a-e34a-43c3-a727-aead95d7704f" />


### Result:
Thus, the Program is verified successfully
 
## EXP NO:7 C Program TO PRINT TEN SPACE-SEPARATED INTEGERS     IN A SINGLE  LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .
