# CMP9133 - Workshop 10

#### <div align="center">    University of Lincoln</br>
School of Engineering and Physical Sciences</br> 

CMP9133 – Programming Principles</br> </div>

## Landing page

Join workshop 10 at the dedicated [LINK](https://classroom50.org/UoL-SoCS/cmp9133-2627-sema/assignments/w10-multi-threading/accept) 💻

## Task 1: Implement a multi-threaded program to calculate the factorial of a given number.

**Instruction:**

  1. Implement a function `calculateFactorial()` that takes an integer as input and calculates its factorial recursively. 
  2. Divide the workload of calculating the factorial across multiple threads to make use of parallelism, by using the method `calculatePartialFactorial()`.
  3. Create multiple threads, each responsible for calculating the factorial of a subset of the number's range. 
  4. In the `calculateFactorial()` function, join the threads and collect the results.

![355133098-353ea7cd-68a1-4f9c-9e02-1125cd011901](https://github.com/user-attachments/assets/55ce3b54-9cfe-4e29-a812-9692b2c65119)

By implementing this task, you will gain hands-on experience in the following multi-threading concepts:
    
  - Creating and managing threads. 
  - Dividing workload across multiple threads. 
  - Synchronization and thread safety (to avoid race conditions). 
  - Joining threads and collecting results.

## Task 2: Implement a multithreaded program to parallelize matrix multiplication.

**Instructions:**

  1. Create functions to initialize the matrices with random values and display them. 
  2. Implement a function `multiplyMatrices()` that performs matrix multiplication. 
  3. Divide the workload of matrix multiplication across multiple threads to achieve parallelism, by using the method `multiplyMatricesPart()`.
  4. In `multiplyMatrices()`, create multiple threads, each responsible for calculating a subset of the resulting matrix. 
  5. Don't forget to join the threads and collect the results. 

![355133486-8b878f1b-9fb9-4344-8596-b175a24bb033](https://github.com/user-attachments/assets/1d52b370-e121-4ed0-b290-d1e1d8755ad5)

## Task 3: Implement a multithreaded program to simulate a ticket booking system using mutex.

**Instructions:**

  1. Create a C++ program that simulates a ticket booking system for a theatre with a limited number of seats. 
  2. Implement a class TicketBookingSystem that manages the ticket booking process. 
  3. The test file creates a shared resource, such as an instance of the TicketBookingSystem class, to keep track of available seats and booked seats. 
  4. Use a mutex to synchronize access to the shared resource to avoid data races when booking a seat. 
  5. Inspect the test file to get familiar on how multiple threads get initialised in parallel to book a given number of seats.

![355133710-ef94185f-8276-4244-bc20-65ba3a4b4900](https://github.com/user-attachments/assets/87ee5893-9485-4bda-9b23-52e7432eef32)
