EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

Aim:
To write a C program to display stack elements using an array.
Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
Program:
```
#include <stdio.h>

int stack[100], top = -1;

void display()
{
    int i;

    if(top == -1)
    {
        printf("Stack is empty");
    }
    else
    {
        printf("Stack elements:\n");

        for(i = top; i >= 0; i--)
        {
            printf("%d\n", stack[i]);
        }
    }
}

int main()
{
    stack[++top] = 10;
    stack[++top] = 20;
    stack[++top] = 30;

    display();

    return 0;
}
```


Output:

<img width="327" height="80" alt="image" src="https://github.com/user-attachments/assets/fb128d66-e3b0-4de5-923c-4e272f548a9b" />




Result:
Thus, the program to display stack elements using an array is verified successfully.
 

EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
Program:
```
#include <stdio.h>

float stack[100];
int top = -1;

void push(float x)
{
    if(top == 99)
    {
        printf("Stack Overflow");
    }
    else
    {
        stack[++top] = x;
        printf("Element pushed successfully");
    }
}

int main()
{
    float x;

    printf("Enter element: ");
    scanf("%f", &x);

    push(x);

    return 0;
}
```

Output:

<img width="319" height="52" alt="image" src="https://github.com/user-attachments/assets/d254d36c-1809-4a22-b4af-0cab0e967131" />



Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
Aim:
To write a C program to display queue elements using array

Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
Program:
```
#include <stdio.h>

int queue[100];
int front = 0, rear = -1;

void display()
{
    int i;

    if(rear == -1)
    {
        printf("Queue is empty");
    }
    else
    {
        printf("Queue elements:\n");

        for(i = front; i <= rear; i++)
        {
            printf("%d\n", queue[i]);
        }
    }
}

int main()
{
    queue[++rear] = 10;
    queue[++rear] = 20;
    queue[++rear] = 30;

    display();

    return 0;
}
```

Output:
<img width="556" height="86" alt="image" src="https://github.com/user-attachments/assets/6a0541f4-9572-4462-8f11-9be26cf07bd2" />



Result:
Thus, the program to display queue elements using array is verified successfully.


 
EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
Aim:
To write a C program to insert elements in queue using array.

Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

Program:
```
#include <stdio.h>

float queue[100];
int front = 0, rear = -1;

void enqueue(float x)
{
    if(rear == 99)
    {
        printf("Queue is full");
    }
    else
    {
        queue[++rear] = x;
        printf("Element inserted successfully");
    }
}

int main()
{
    float x;

    printf("Enter element: ");
    scanf("%f", &x);

    enqueue(x);

    return 0;
}
```

Output:
<img width="377" height="56" alt="image" src="https://github.com/user-attachments/assets/58da2d62-660f-423a-8dd9-dc1389c6821f" />


Result:
Thus, the program to insert elements in queue using array is verified successfully.



 
EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY



Aim:

To create a function in C that deletes an element from a queue implemented using an array.

Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



Program:
```
#include <stdio.h>

int queue[100];
int front = -1, rear = -1;

void delete()
{
    if(front == -1)
    {
        printf("Queue is empty");
    }
    else
    {
        printf("Deleted element: %d", queue[front]);

        front++;

        if(front > rear)
        {
            front = -1;
            rear = -1;
        }
    }
}

int main()
{
    queue[++rear] = 10;
    front = 0;

    queue[++rear] = 20;
    queue[++rear] = 30;

    delete();

    return 0;
}
```
Output:
<img width="261" height="34" alt="image" src="https://github.com/user-attachments/assets/073a1683-a743-4837-a010-c8714d43eef1" />



Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
