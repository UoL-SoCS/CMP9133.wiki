# CMP9133 - Workshop 1


#### <div align="center">    University of Lincoln

School of Computer Science

CMP9133 – Programming Principles</div>


## Task1: Create a Github Account

In case you don't have a GitHub account, you can create one at this [link](https://github.com/signup). 
You **MUST** use always the same GitHub account when solving the assessments for this module, since we will keep a list of tuples `<student_id, student_name, student_surname, github_id>` and we allow submission only from one account per student.

Having said so, please fill this [form](https://forms.office.com/e/Rr7L7R4PTc) before continuing with the tutorial 😀

## Task2: Setup coding environment

  1. Access the Workshop environment at the following [link](https://classroom.github.com/a/u56-QyKg).
     You will be greeted by the following message, and you need to accept the assignment.
     ![1](https://github.com/user-attachments/assets/6ab82a3b-df2a-4853-bb63-e576572d5a3d)
  2. After having accepted the new assignment, please open your development environment by clicking on the black button ("Open in GitHub Codespaces")) 
     ![2](https://github.com/user-attachments/assets/de6ddcc9-4937-4187-8816-b279160c6b9f)


  3. After some loading time, an instance of Visual Studio Code should be visible within your browser, similarly to what you can see in the following image
       ![3](https://github.com/user-attachments/assets/a244cb7a-a6c2-4be6-96c3-02e89790feb1)
  4. (Optional) If you are already familiar with VS Code and you have linked it to your GitHub account previously, you may log in to synchronise your own settings and extension.

## Task3: Hello, World!

As the first task for this module, you need to implement a very simple script that outputs in the console the string `Hello, World!`

**Instructions:**

  1. To do so, please modify the function `getHelloWorld()` in the file `hello_world.cpp`.
  2. Open the terminal from the `View -> Terminal` menu
  3. Compile the file project by typing `make` and pressing `Enter` on your keyboard. If the compilation succeded, a new file called `a.out` should appear among the list of files in the project
     
      ![4](https://github.com/user-attachments/assets/075dd303-78dd-4075-bee9-45f548266e3e)

  5. Run the executable by typing in console `./a.out`
     In case your solution passed the test, you should obtain something like the following:
     ![5](https://github.com/user-attachments/assets/a162ae34-6aad-4269-831c-cadb0feb3dba)

     Differently, if your implementation is not acceptable, you may get something like the following
      ![6](https://github.com/user-attachments/assets/fa9ae426-2be7-42dc-8746-aa8259e41d3c)
     Carefully inspecting the console may suggest how the implementation must look to pass the test.
     Similarly, you can also check the `hello_world_test.cpp` file to better understand what output the tests expect.

## Task 4: Submit your solution

  1. When you are happy with your solution, it's now time to submit it online for being graded. You may see on the left an icon looking like a tree with a badge on it. Clicking on it will open a side menu for performing version control on our project:

       ![7](https://github.com/user-attachments/assets/b1ad85be-a16f-403b-a6b5-1fd6072d4a1a)
  
  3. At this point, we want to `commit` the modification we made to the file `hello_world.cpp`. As such, click on the `+` symbol appearing when you hover with your mouse on this file. By doing so, we will add the `hello_world.cpp` file to the list of files staged for commit:

      ![8](https://github.com/user-attachments/assets/ab621c71-c91b-4e9b-8040-84dcf409ad44)

  4. We now need to specify a message for our commit. It must be anything informative about what we have done. You can simply type "Solution" in the text box and then press the green button. You should see now some files need to be synchronised between our project and the remote:

      ![9](https://github.com/user-attachments/assets/9037d2d6-218d-413a-9627-5cdc884e1177)

  5. Now press on the small arrow pointed up to push your changes to the cloud and submit your solution.

      ![10](https://github.com/user-attachments/assets/5fafba00-1187-4ff2-9b2b-b7838e66333e)

  6. You can now check on the Workshop page if you passed the test run in the cloud and graded. You should get an image similar to the following one, with a green tick or a red cross next to your submission depending if you passed the test or not. You can click on it to see more details.

      ![11](https://github.com/user-attachments/assets/49d0a35c-e6aa-400b-986c-a64c9f7902ae)

## NOTE

The test files are protected, meaning that if you try to modify them to pass the test, this will be notified to us visually, with a label next to your submission. As a result, even in the case you successfully pass the test, we will consider you didn't make any submissions and you will incur a score of `0` for this specific workshop.

![12](https://github.com/user-attachments/assets/514becf1-7da2-4a08-b386-4388621d52ed)




