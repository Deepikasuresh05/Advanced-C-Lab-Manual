EXP NO:21 C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER
4.	Declare variables k and c to keep track of the book index and the total number of books.
5.	Use a for loop to iterate over the queries.
 
Program:
```
#include<stdio.h>
#define MAX_BOOKS_PER_SHELF 100
int main()
{
    int n,m;
    scanf("%d%d",&n,&m);
    int shelfs[n][100];
    int shelf_size[n];
    for(int i=0;i<n;i++)
    {
        shelf_size[i]=0;
    }
    for(int i=0;i<m;i++)
    {
        int query;
        scanf("%d",&query);
        if(query==1)
        {
            int x,y;
            scanf("%d%d",&x,&y);
            shelfs[x][shelf_size[x]]=y;
            shelf_size[x]++;
        }
        else if(query==2)
        {
            int x,y;
            scanf("%d%d",&x,&y);
            printf("%d\n",shelfs[x][y]);
        }
        else if (query==3)
        {
            int x;
            scanf("%d",&x);
            printf("%d\n",shelf_size[x]);
        }
    }
    return 0;
}

```
Output:

<img width="276" height="223" alt="image" src="https://github.com/user-attachments/assets/23f09bad-0eb3-4425-87d2-93a9784de421" />

Result:

Thus, the program has been verified successfully.
All outputs were obtained as expected, the logic was validated, and the execution was completed without any errors or issues.

 
EXP NO:24 C PROGRAM PRINT THE SUM OF THE INTEGERS IN THE ARRAY.
Aim:
To write a C program print the sum of the integers in the array.

Algorithm:
1.	Declare a variable n to store the number of integers.
2.	Use scanf to take an integer n as input.
3.	Declare an array a of size n to store the integers.
4.	Declare a variable sum and initialize it to zero.
5.	Use a for loop to iterate n times:
6.	Use scanf to input each integer and add it to the sum.
7.	Print the final sum using printf.



Program:
```
#include<stdio.h>
int main()
{
    int n;
    scanf("%d",&n);
    int arr[n];
    int sum=0;
    for(int i=0;i<n;i++)
    {
        scanf("%d",&arr[i]);
        sum+=arr[i];
    }
    printf("%d",sum);
    
    
}
```
Output:

<img width="740" height="218" alt="image" src="https://github.com/user-attachments/assets/9a19841a-ca5c-4ac3-a436-020ee6e5fb5b" />


Result:

Thus, the program has been verified successfully.
All outputs were obtained as expected, the logic was validated, and the execution was completed without any errors or issues.


 
EXP NO 25: C PROGRAM TO COUNT THE NUMBER OF WORDS IN A      SENTENCE



Aim:

To write a C program that counts the number of words in a given sentence.

Algorithm:

1.	Input the sentence: Take a sentence from the user.
2.	Initialize a counter variable: This will keep track of the number of words.
3.	Process each character of the sentence:
o	Iterate through the sentence, checking each character.
o	If a character is not a space, it may belong to a word. If it's the first non-space character after a space or at the start, increment the word count.
4.	Handle spaces and punctuation: Skip over spaces, punctuation marks, and consider each word as a sequence of characters separated by spaces.
5.	Display the result: After processing the sentence, output the total word count.



Program:
```
#include<stdio.h>
#include<string.h>
int main()
{
    char str[100];
    fgets(str,sizeof(str),stdin);
    int len=sizeof(str);
    int count=1;
     for(int i=0;i<len-1;i++){
         if(str[i]==' ')
         count++;
         
     }
     printf("Total number of words in the string is :%d",count);
    return 0;
}
```

Output:

<img width="945" height="175" alt="image" src="https://github.com/user-attachments/assets/310bffdd-11f0-404c-ab8c-296c483f31d2" />


Result:


Thus, the program has been verified successfully.
All outputs were obtained as expected, the logic was validated, and the execution was completed without any errors or issues.
