# CMP9133 - Workshop 1


#### <div align="center">    University of Lincoln

School of Computer Science

CMP9133 – Programming Principle</div>


## Task1: Create a Github Account

In case you don't have a GitHub account, you can create one at this [link](https://github.com/signup). 
You **MUST** use always the same GitHub account when solving the assessments for this module, since we will keep a list of tuples `<student_id, student_name, student_surname, github_id>` and we allow submission only from one account per student.

Having said so, please fill this [form](https://forms.office.com/e/Rr7L7R4PTc) before continuing with the tutorial 😀

## Task2: Setup coding environment

  1. Access the Workshop environment at the following [link](https://classroom.github.com/a/sABNxXnr).
     You will be greeted by the following message, and you need to accept the assignment.
     ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355165259-a8e5e4cd-0ed0-433f-baef-931306a6424a.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T190931Z&X-Amz-Expires=300&X-Amz-Signature=ee3fb5514798e2f5ecfc9f92704376e4c63e442f414431ff493164ccb3da8738&X-Amz-SignedHeaders=host)
  2. After having accepted the new assignment, please open your development environment by clicking on the black button ("Open in GitHub Codespaces"))
      ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355165717-8a33c2a6-69a0-4a26-82c9-02d56dbf8e5d.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191021Z&X-Amz-Expires=300&X-Amz-Signature=28f20298e47effeca29108065603d003ce948ca4407be2e3396dd941b976c3ab&X-Amz-SignedHeaders=host)
  3. After some loading time, an instance of Visual Studio Code should be visible within your browser, similarly to what you can see in the following image
       ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355166213-a53e5529-ed0c-46de-8ef2-1371e27fb076.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191117Z&X-Amz-Expires=300&X-Amz-Signature=728dad93ffdc163a97b461d8bbea3e0bda935cbbbfa3b52e618d10c91b673c79&X-Amz-SignedHeaders=host)
  4. (Optional) If you are already familiar with VS Code and you have linked it to your GitHub account previously, you may log in to synchronise your own settings and extension.

## Task3: Hello, World!

As the first task for this module, you need to implement a very simple script that outputs in console the string `Hello, World!`

**Instructions:**

  1. To do so, please modify the function `getHelloWorld()` in the file `hello_world.cpp`.
  2. Open the terminal from the `View -> Terminal` menu
  3. Compile the file project by typing `make` and pressing `Enter` on your keyboard. If the compilation succeded, a new file called `a.out` should appear among the list of files in the project
     
      ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355156210-a5da77cd-c5a9-445b-97e7-c2de41015a39.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191148Z&X-Amz-Expires=300&X-Amz-Signature=a12eeb4a26803838eba866f564ffbccab2f96823574efa6ae78c85ec8ee8eb98&X-Amz-SignedHeaders=host)

  5. Run the executable by typing in console `./a.out`
     In case your solution passed the test, you should obtain something like the following:
     ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355156635-335b1ffa-8bc2-46be-95f2-8ce22e4cb91b.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191206Z&X-Amz-Expires=300&X-Amz-Signature=580ced659fd7acb9d82b27d7ff6632f7a63965622070d0457fd4681fc685ccb4&X-Amz-SignedHeaders=host)

     Differently, if your implementation is not acceptable, you may get something like the following
      ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355156926-e1bd356c-d257-4ba7-865b-98dceb48dbb6.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191223Z&X-Amz-Expires=300&X-Amz-Signature=e7b4cdef7206d50885d8d56549ef72db2a1f1c7ad4c639e6a3efd6a1638670a7&X-Amz-SignedHeaders=host)
     Carefully inspecting the console may suggest how the implementation must look like in order to pass the test.
     Similarly, you can also check the `hello_world_test.cpp` file to better understand what output the tests expects.

## Task 4: Submit your solution

  1. When you are happy with your solution, it's now time to submit it online for being graded. You may see on the left an icon looking like a tree with a badge on it. Clicking on it will open a side menu for performing version control on our project:

       ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355168044-c38ec856-b74b-45a0-b37a-5e0b61d9b2b6.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191250Z&X-Amz-Expires=300&X-Amz-Signature=15afc74d77e60ef24eede81aac97e3e653b70ae6b930bb5ed16cb06513519eb7&X-Amz-SignedHeaders=host)
  
  3. At this point, we want to `commit` the modification we made to the file `hello_world.cpp`. As such, click on the `+` symbol appearing when you hover with your mouse on this file. By doing so, we will add the `hello_world.cpp` file to the list of files staged for commit:

      ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355168806-9e4c6bab-3d63-4a5c-9e46-80caf83583f0.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191303Z&X-Amz-Expires=300&X-Amz-Signature=d1d8cb2f059cf181c72ef8d6188454e470bd6ae0e44f2eb37f9971aac1b69ea4&X-Amz-SignedHeaders=host)

  4. We now need to specify a message for our commit. It must be anything informative about what we have done. You can simply type "Solution" in the text box and then press the green button. You should see now there are some files that need to be syncronised between our project and the remote:

      ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355169373-500bbd89-0e8f-446f-b0a6-290ad0582aa7.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191316Z&X-Amz-Expires=300&X-Amz-Signature=534bd49e95f20876dc2a2cb1b7d28d3dee9c99e8fb2d4c93772d66253eb0e945&X-Amz-SignedHeaders=host)
  5. Now press on the small arrow point up for pushing your changes to the cloud and submit your solution.

      ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355173497-d03813dd-8b18-44d9-8a1b-8001f3f942b9.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191327Z&X-Amz-Expires=300&X-Amz-Signature=e498f141b53805fb990e841d503da22b1044440ed8e4d6bf0e14bd35e93a59c4&X-Amz-SignedHeaders=host)

  6. You can now check on the Workshop page if you actually passed the test run in the cloud and graded. You should get an image similar to the following one, with a green tick or a red cross next to your submission depending if you passed the test or not. You can click on it to see more details.

      ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355174325-3efd7430-936f-469d-bc90-b94fb8e4b733.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191338Z&X-Amz-Expires=300&X-Amz-Signature=bc3f861fd426cfda188cab7444351e4abf8944027ab55a7da8b1f9d21b14a2be&X-Amz-SignedHeaders=host)

## NOTE

The tests files are protected, meaning that if you try to modify them to pass the test, this will be notified to us visually, with a label next to your submission. As a result, even in the case you successfully pass the test, we will consider you didn't make any submission and you will incur into a score of 0 for this specific workshop.

![image](https://github-production-user-asset-6210df.s3.amazonaws.com/6864853/355176401-db407e1d-9123-42d0-ad98-cae2b4251dd9.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240924%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240924T191350Z&X-Amz-Expires=300&X-Amz-Signature=bc3143218229887be754a281bdb3cb5c5dfea15a5482df4d2ee3435521c19fe0&X-Amz-SignedHeaders=host)




