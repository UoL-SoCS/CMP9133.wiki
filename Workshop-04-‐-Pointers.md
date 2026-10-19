# CMP9133 - Workshop 4


#### <div align="center">    University of Lincoln</br> 
School of Engineering and Physical Sciences </br> 

CMP9133 – Programming Principles</br> </div>


## Landing page

Join the fourth workshop at the dedicated [LINK](https://classroom50.org/UoL-SoCS/cmp9133-2627-sema/assignments/w4-pointers/accept) 💻


## Task 1 

Try to answer most of the following brief questions as part of the file àrray_pointer.hpp` to understand how pointers work under different situations (e.g., pointing at variables, passing them to functions, pointing at constants). You may create a C++ console application for each of the questions.

**Question 1: Pointer Basics**
1. Declare an integer variable `num` and initialize it with the value `42`. 
2. Declare a pointer named `ptr` that points to the address of `num`. 
3. Using the pointer `ptr`, modify the value of num to `87`. 

**Question 2: Dynamic Memory Allocation**
1. Write a program to dynamically allocate memory for an integer. 
2. Read an integer value from the user and store it in the allocated memory. 
3. Display the value stored in the allocated memory. 

**Question 3: Array and Pointer Relationship**     
1. Declare a pointer named `arrPtr` and make it point to the first element of the array. 
2. Using pointer arithmetic, modify the value of the second element to `25`. 

**Question 4: Pointer to Pointer**
1. Declare a pointer `ptr1` that points to the address of `num1` passed as argument. 
2. Declare another pointer `ptr2` that points to the address of `ptr1`. 
3. Using `ptr2`, modify the value of `num1` to `200`. 

**Question 5: Passing Pointers to Functions**
1. Write a function called `swapValues` that takes two integer pointers and swaps their values. 

**Question 6: Pointers and Strings**
1. Declare a pointer to a character named `strPtr` and make it point to the start of the array of char passed as argument. 
2. Using pointer arithmetic, print each character of the string one by one until the null terminator is reached. 

**Question 7: Pointer to Constant** 
1. Declare a pointer named constPtr that points to `constVar`. 
2. Return the value pointed by constPtr.

**Question 8: Pointer Arithmetic**
1. Declare an integer pointer `intPtr` that points to the third element of the array passed as argument. 
3. Perform pointer arithmetic to access the second and fourth elements using `intPtr`, adding these elements to a `result`vector (NB: you may want to use the function `push_back()`. 

## Task 2

You are required to implement a program that manages a dynamic array of integers, as part of the file `dynamic_array_manipulation.hpp`. Your program should allow users to perform various operations on the array, including inserting elements, deleting elements, and displaying the contents of the array.

**Instructions:**
1. Define a class named `DynamicArray` with the following private attributes:
    - An integer pointer named `array` to store the dynamic array.
    - An integer variable named `size` to store the current size of the array.
    - An integer variable named `capacity` to store the maximum capacity of the array (how many elements it can store maximum).
2. Implement the following public methods for the `DynamicArray` class:
    - A constructor that initializes the initial capacity of the array, its size, and allocates enough memory for the array.
    - A destructor that deallocates memory for the dynamic array.
    - `void insert(int value)`: Adds the given value to the end of the array - NB: pay attention if `size > capacity` and allocate more space
    - `bool remove(int value)`: Removes the first occurrence of the given value from the array.
    - `void display()`: Displays the elements of the array.

Note: Make sure to handle memory allocation, deallocation, and dynamic array resizing correctly in your `DynamicArray` class.
