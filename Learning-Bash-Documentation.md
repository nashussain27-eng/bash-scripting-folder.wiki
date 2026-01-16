Welcome to the bash-scripting-folder wiki!

## What is Bash Scripting? 

Bash scripting is a command-line tool to interact with your computer. 


### Bash Script: 
A file containing a series of commands you want to execute automatically. 


### Why learn Bash? 
#### Automate Tasks - It saves time on repetitive actions. 
#### Manage systems - With Bash scripting, you are able to handle files, software install and system configruations. Process data and automate backups.  
#### Boost efficiency - You are able to get more done with less typing!
#### Perform complex operations all through the power of scripting. 

<img width="809" height="362" alt="image" src="https://github.com/user-attachments/assets/cfe36c0c-8639-4a25-b316-90f5661bc104" />



<img width="819" height="279" alt="image" src="https://github.com/user-attachments/assets/bca4d72c-4473-4bd6-a877-6919bfdcf14c" />




### The "Shebang" line
Also known as a hash bang or interpreter directorive. 

First line that you will find in any bash script which is the "SheBang" line. #!/bin/bash 
When we use the she bang script, we are asking the OS to interpret the script using bash. 

Provides flexibility, for example, #!/usr/bin/python3 or other programming languages like ruby > #!/usr/bin/ruby

Remmeber when creating bash scripts, they are executable so you need to give the file the executable permission using chmod. 
chmod +x greet2.sh

use ls -l to confirm this. 

./greet.sh 
sh greet.sh
bash greet.sh 

The Shebang command is not just limited to the bash shell, there are other interpreters. It specifies the handler of the script through shell or an interpreter. 

It enables consistant exeuctable scripts across different environments regardless of whatever shell you are using. 

The Shebang line should always be the first line and be mindful of any typos. 



### Comments
Comments are lines in a script that are not executed as part of the code. 

Instead they serve as informative text for us to read the script. 

Adding comments to your scipt is best practice because it helps you and others understand the purpose, functionality and logic of the script.


In bash, there are 2 type of comments, a single line command and a multiline comment. 


<img width="406" height="305" alt="image" src="https://github.com/user-attachments/assets/6bff4808-f610-4b6a-a9d6-b356badf77b2" />


The # symbol is used for single line. 
The :'   ' is used for multiline. 

It makes it easier to understand your code. 

 

### Running scripts from anywhere


<img width="826" height="371" alt="image" src="https://github.com/user-attachments/assets/669c4f7f-579e-46e6-aa7e-d969484649ff" />



<img width="352" height="44" alt="image" src="https://github.com/user-attachments/assets/a2c10e97-f2c0-41c1-ab62-b6cca8f2536e" />



## Variables
Variables are an essential component of Bash Scripting 

Store and manipulate data. In bash, they are like containers that holds data, string and numbers. 

They provide a way to store value to access and modify throughout the script. 

Vairable interpretation. 

Names are inserted into the string. Variables are created using the assignment operator =

To access the value of a variable, we prepend the name of the variable with a $ sign. 

Variables can hold different types of data such as strings, numbers and arrays. 

Variable interpretation allows you to use variables in strings to create dynamic output. 



<img width="388" height="361" alt="image" src="https://github.com/user-attachments/assets/67a1a31a-32de-4270-b9ec-06a5173a4f12" />



<img width="338" height="135" alt="image" src="https://github.com/user-attachments/assets/98b85e4f-6f12-47c9-8f7d-d8105aa70afe" />



## Parameters 

Passing parameters to bash scripts 

Allowing input in the command line makes your scripts more versatile and interactive. 

These scripts allow you to customise your script and change the behaviour. 



<img width="287" height="208" alt="image" src="https://github.com/user-attachments/assets/96b97bd3-268c-4cfc-bb18-224f1f62528c" />



<img width="479" height="257" alt="image" src="https://github.com/user-attachments/assets/ec9e2445-96f3-4482-9e25-893f07489dff" />



<img width="304" height="247" alt="image" src="https://github.com/user-attachments/assets/7f98fb02-f952-4742-a2a8-6f87e5066f7e" />



<img width="460" height="119" alt="image" src="https://github.com/user-attachments/assets/00fee6d5-e8ef-49d0-89ef-d1dbed345488" />



The echo command in that line will output all the parameters passed to the script. 

Parameters are provided after the script name when executing a script. 

Inside the script, paramaters can be access using $1, $2, $3 and so on based on thier position. 

The special variable "$@" can access all the paramaters passed the script. 

By allowing inputs through the script, you can make inputs interactive and versatile. 



## Arithmetic Expansion 
Arithmetic expansion allows us to perform calculations using the values of variables of values and parameters. This provides a convenient way to perform dynamic calculations into our scripts. 



<img width="550" height="298" alt="image" src="https://github.com/user-attachments/assets/e769be7f-5158-429f-8ddb-bce30e74682b" />



<img width="397" height="77" alt="image" src="https://github.com/user-attachments/assets/be3b6191-32db-4cea-a6ff-6ba613185260" />



<img width="407" height="298" alt="image" src="https://github.com/user-attachments/assets/011cc5f0-978f-409e-8cc3-49c2106e2c5f" />



<img width="385" height="71" alt="image" src="https://github.com/user-attachments/assets/4d7114ec-791d-4670-bb1d-e7f39c771ae8" />



The 3 benefits of arithmetic expansions is that it allows: 
* Mathmatical calculations and expression evaluation within bash script
* It allows the incorporation of variables and parameters into the calculation making scripts more dynamic and flexible.
* Concise and readable syntax  using the $ and (()) notations. 


We gave the length and width values to perform the calculations. 


## Arithmetic Expansion with Parameters 
This allows us to take input from the user from the command line argument and perform calculations based on those values. 

This gives us that flexibility and interactivity to our scripts. 



<img width="433" height="337" alt="image" src="https://github.com/user-attachments/assets/86ca6a7f-13bf-4953-b297-870f93dac78c" />





<img width="511" height="170" alt="image" src="https://github.com/user-attachments/assets/99613a2d-ee8a-4409-aa86-1f7d1f87920b" />






It enables us to create dynamic scripts that can accept user input and perform calculations based on those inputs. 





## else and elif 
The structure of else and if being combined to together. Else can be used to return output that is false. Here is the strucutre of if and else being used together. 

1.if condition
2.then
3.    # Code block if condition is true
4.else
5.    # Code block if condition is false
6.fi



<img width="523" height="974" alt="image" src="https://github.com/user-attachments/assets/354dd1dd-bf45-4f4f-a756-b7a1e0d855fd" />





<img width="491" height="1017" alt="image" src="https://github.com/user-attachments/assets/2a393bad-7a7d-4ac0-9e25-ac798a9ae952" />




The else close can be very useful when combined with complex conditions or multiple "if" statements. elif close can be used for multiple if statements. 


Elif allows you to add another condition if the first condition if false. 


<img width="606" height="976" alt="image" src="https://github.com/user-attachments/assets/b9e1ea02-31ff-4184-95bf-bff5076bee56" />




The else close provides an alternative code block to be executed when the "if" condition is false. 
When the if condition is false, we can put in the elif condition otherwise we resort to the else close which executes the command. 

So therefore the else close is used in conjection with the if statement and can be combined with the elif keyword for more complex conditions. 

It adds flexibility and versatility to our bash scripts which allows us to handle alternative paths based on condtion evaluation. 



## Nested If Statements 

Allows us to create more complex decision-making strucutres by embedding if statements within other if statements. 



<img width="719" height="967" alt="image" src="https://github.com/user-attachments/assets/7ba07269-97c8-47b3-953b-e6175e2f29f6" />




<img width="789" height="1039" alt="image" src="https://github.com/user-attachments/assets/a8064d45-be1a-425e-ab25-1e35ae7fad5f" />




<img width="705" height="1045" alt="image" src="https://github.com/user-attachments/assets/c9f60ae7-b647-46f0-b9c5-85ec97b6bcea" />



Nested if statements offer benefits. It allows the evaluation of multiple conditions and executable code blocks based on there results. 

They provide a way to handle complex decision making scenarios and enhance the flexibility and versatility of bash scripts making it easier to adapt to different situations. 




## while Loops
While loops allow you to repeatedly execute a block of code as long as certain condition remains true. They provide a powerful tool to automating tasks and integrating over data.

They enable you to execute a block of code untill a statement becomes false. 

This is the structure of a while loop: 
1. while condition 
2.do
3.      #Code to be executed
4.done 
5.
6.
 
The loop will continue untill the condition becomes false. Once the condition becomes false, it exits the loop and the while loop finishes. 



<img width="577" height="1042" alt="image" src="https://github.com/user-attachments/assets/ef194c54-e55b-471f-93df-148546f9263b" />




while loops can also be used to process data in arrays of files allowing you to automaate tasks that involve iterative operations. 



<img width="861" height="254" alt="image" src="https://github.com/user-attachments/assets/589fcc45-0538-441e-af83-d47a25937a34" />








<img width="626" height="1045" alt="image" src="https://github.com/user-attachments/assets/ce777b0f-9587-4fe3-81cd-7ba2682946d8" />



In the script above: 
The Array named "fruits" is defined containing three strings: "Apple", "Banana" "Orange". 
The Counter: An index variable is set to 0 to act as a starting point for the loop. 
The condition: The while loop checks if the index is less than (-lt) the total number of items in the array. (${#fruits[@]}. 
The Action: Inside the loop, it prints the fruit at the current index and then increments the index by one through ((index++)) so it can move to the next item in the next cycle. 
"do" - Command within this clock will be executed repeatedly as long as the loop condition is true. 

${#fruits[@]}:
* ${fruits}: This refers to the first item in the array. 
* [@]:This symbol tells Bash to look at all elements in the array rather than just one. 
* #:When placed at the beginning of the variable name inside the curly braces, it changes the output from the "content" of the variable to the "count" or length of the variable. 


Purpose of while loops: 
It is designed to repeat the block of code as long as the specific condition remains true. They are commonly used for:
* Iterating through data: moving through a list or array untill every item has been processed
* Reading files: Processing a document line by line until the end of file is reached.
* Waiting for input: Keeping a program running until a user types a specific "quit" command. 
* Indefinite Tasks: Running a background process or server that should only stop if an error occurs or a manual stop signal is sent. 




## for loops
for lops allow you to iterate a sequence of values and perform repetitive tasks. 

Powerful tool for automating operations and processing data. Enable you to execute a block of code for specified number of iterations. 

Structure of using the for loop:
* for variable in sequence 
* do
      #Code block to be executed
* done

* (()) used for arithmetic calculations
++ is the expressin used for adding 1. 



<img width="501" height="971" alt="image" src="https://github.com/user-attachments/assets/cff52143-9636-407e-9c98-e59a3987a4d2" />




As the loop progresses, it prints the numbers 1 to 5 sequentially as specified by the loop condition i++. 





<img width="551" height="1042" alt="image" src="https://github.com/user-attachments/assets/8656678d-1327-43e4-9e59-e0e3e182189f" />




<img width="590" height="1021" alt="image" src="https://github.com/user-attachments/assets/4e2753a3-5a16-4490-be65-b34a0f8d67c3" />




for loops are used to iterate over a sequence of values. The variable in the loop takes on each value in the sequence and the code block between the do and done keywords. It is executed for each iteration. 

For loops can be used for arrays, list of values or ranges to automate repetitive tasks and process data systematically. 



## break and continue
break and continue provide addtional control within for and while loops. 

This allows you to interrupt or skip iterations based on specific conditions. They give you the flexibility to interrupt a loop. 



<img width="568" height="1040" alt="image" src="https://github.com/user-attachments/assets/2cafaeef-d55b-40e3-ae99-2bc9e9cb7184" />



The continue statement allows you to skip the rest of the current iteration and move onto the next iteration of the loop. So in the code if I sway "break" with "continue" it will skip the value "3". 




<img width="542" height="948" alt="image" src="https://github.com/user-attachments/assets/c6aa77be-4683-4dbb-b424-5787071fc93a" />




The break and continue statements can also be used with while loops. The behaviour remains the same. 




<img width="748" height="1040" alt="image" src="https://github.com/user-attachments/assets/aaea6e3e-063e-469b-9be6-ccb08fa68037" />








<img width="573" height="1046" alt="image" src="https://github.com/user-attachments/assets/d17a75dd-af3a-4195-9a21-37198e6fc8b7" />






The break statement exits the innermost loop it is placed in. The continue statement skips the rest of the current iteration for the loop and moves onto the next iteration. Both break and continue statements can be used with for and while loops to fine-tune the behavior of loops.



## Basics of functions
Functions allow us to turn our code into modules, improve script organization, enhance re-suability.


Functions are like mini programs within our bash scripts. They encapsulate a set of instructions that can called or executed whenever needed. 


The structure of a function in bash:
* function_name() {
*    # code block to be executed
* 
* }




<img width="566" height="1048" alt="image" src="https://github.com/user-attachments/assets/cbdaa7bc-1f2a-45de-9513-6d39aafe0075" />






Functions can also accept parameters which allows us to pass data to them and make them more flexible and reusable 




<img width="699" height="1045" alt="image" src="https://github.com/user-attachments/assets/c812c31e-7885-4a64-9542-56e1b8db5b39" />







<img width="591" height="1046" alt="image" src="https://github.com/user-attachments/assets/96de824c-0130-47d4-b505-eddab007d071" />






Functions are defined using the function name followed by parantheses() and then curly braces{}. Then you encapsulate the code within the curly braces. 

Functions can be called using the function name and we can accept parameters to make them more flexible and reusable. 




## Parameters 
Paramters allow us to pass data to functions making them more versatile and adaptable. Function parameters provide a way to pass data to enable them to perform specific tasks based on different inputs.There are 2 types of parameters: 
* Positional parameters
* Special parameters

Bash Provides a set of parameters that can be accessed within functions. 

* $# holds the count of arguments. 




<img width="521" height="1024" alt="image" src="https://github.com/user-attachments/assets/cbed1d3a-4f1f-439b-abfa-4d074c1509f1" />




Positional arguments allow us to pass data to functions and access them using numbered variables like $1 and $2. 
Special parameters provide additional information about the script and the arguments past through it such as $# for number of arguments and $0 for the name of the script. $@ for all arguments. These are know as special parameters. 






## Incorporating user input within our fucntions. 
User input allows our scripts to interact with users to make them more dynamic and responsive. 

By accepting user input, we can create powerful and interactive scripts. 





<img width="519" height="1037" alt="image" src="https://github.com/user-attachments/assets/e3fa5b85-4984-4f16-b57e-009fa6e98a50" />








<img width="508" height="1045" alt="image" src="https://github.com/user-attachments/assets/1b430ea8-17f6-417a-988c-6f16af60dbac" />








<img width="482" height="1045" alt="image" src="https://github.com/user-attachments/assets/63dc3fa0-3b50-4a93-a19e-e615b1df162d" />






The "read" command is useful for interactive promopts. Allowing users to enter information within the script. 

Command line arguments provide a direct way to pass user input when calling functions. By combining both methods, we can create functions that offer flexibility in how the user input is accepted. 

We explored how user input is accepted within fucntions of bash scripting. By leveraging user input, we create interactive versatile scripts that cater to specific user needs. 




## Handling Bad Data
Handling bad data within functions. This refers to invalid or unexpected inputs that may cause errors or undesired behaviour within our scripts. 

By implementing data handling techniques, we can ensure our functions handle bad data and provide informative feedback to the user. 

First understand how to validate user input within functions. One way to achieve this is by using conditional statements to check the validity of the input. 





## Piping |
Piping allows us to pass the input of one command to another command. It's a powerful feature in bash that allows us to connect commands and pass the output of one command as input to another. 



Structure of the Piping command: 
* get_file_count () {
*       local directory="$1"
*       local file_count


*      file_count=$(ls "$directory | wc -l)

* echo "Number of file in $directory: $file"

* }

* get_file_count "./"







<img width="605" height="1017" alt="image" src="https://github.com/user-attachments/assets/a6324930-53b1-4eb0-86f0-1cd278a42b5a" />











<img width="719" height="1025" alt="image" src="https://github.com/user-attachments/assets/f52bfa0d-730a-4ce0-97e4-c9defe2ec4b1" />








Piping allows us to pass the output of 1 command as an input for another command using the pipe symbol. Piping within functions enable us to form advanced data operations and store the results in variables. We can combine piping with other functions to create more complex data manipulation pipelines.  




## Introduction to Error Handling

One of the key aspects of writing robust and reliable scripts is error handling. 

Errorhandling is about forseeing where things can go wrong and taking appropriate measures to handle those situations rather than letting the scripts crash or continue in an arroial state. 

Effective error handling can save a lot of scripts making them more reliable and trustworthy. 







<img width="851" height="970" alt="image" src="https://github.com/user-attachments/assets/faa50de4-ab84-4e3f-9308-7e5ad75ddaa3" />







An unhandled error can cause the entire scipt to stop or crash leading to significant problems. Error handling comes in when perform critical tasks. 





<img width="706" height="1047" alt="image" src="https://github.com/user-attachments/assets/ef386715-a8ba-4ff5-9919-78d13dcd1e71" />







## if Statements Recap for Error Handling 




<img width="576" height="1046" alt="image" src="https://github.com/user-attachments/assets/ab4c8d7d-e15d-4f62-8ac6-bcf29b40ac82" />





The script correctly identifies whether our file exists or not usinf the if statements. You could check any conditions and handle situations accordingly. 





## Exit codes 
Whenever a command or script ends, it returns an exit code to the system which is a numerical value that represents whether the command or script has completed successfully or not. 

An exit code of 0 indicates success. 
An exit of 1 or any other value rather than 0 indicates an error. 


For example when you run the ls command which lists directory contents will have an exit code of 0.  

if you run "echo $?", it will show the exit codes from the last command. 




<img width="892" height="1023" alt="image" src="https://github.com/user-attachments/assets/834bae9e-5856-4be6-a202-7e324a99dcf7" />







<img width="868" height="1026" alt="image" src="https://github.com/user-attachments/assets/9e493e4c-cdfc-4a5c-9393-b01af02592af" />








The script quickly identifies whether git is installed on our system and provides an appropriate exit code. Understanding and using exit codes is a critical part of handling error codes correctly. 




## 24: Exit codes




<img width="971" height="1026" alt="image" src="https://github.com/user-attachments/assets/01dd13f4-38e7-4ed8-9310-9a5b8325cce5" />




## 25. Set -e




<img width="673" height="1015" alt="image" src="https://github.com/user-attachments/assets/2da5b853-2465-4a2a-8472-515435bc6ae2" />






## 26. Set -u




<img width="708" height="1042" alt="image" src="https://github.com/user-attachments/assets/4d682d92-42d1-444e-9c4a-50d6e405bbaf" />









<img width="662" height="1044" alt="image" src="https://github.com/user-attachments/assets/beb5f1f1-4644-40c5-9c22-efa350fd7258" />










<img width="643" height="1038" alt="image" src="https://github.com/user-attachments/assets/fe73b668-e447-45b1-bf43-edca8955960f" />











## 27. Set -x






<img width="561" height="1014" alt="image" src="https://github.com/user-attachments/assets/c946be3f-6cdf-4c4b-8215-f7627049046b" />










<img width="569" height="1015" alt="image" src="https://github.com/user-attachments/assets/97a19764-4d0a-496c-9e49-04b125fbc163" />







## 28 set -eux





<img width="691" height="1017" alt="image" src="https://github.com/user-attachments/assets/9d99eef5-81d1-4142-ad1a-b5d433417eba" />









<img width="628" height="1040" alt="image" src="https://github.com/user-attachments/assets/4c74aa99-b489-442e-aebe-5b891ae97f29" />








## 29 More Set Commands 



set -o nounset



<img width="648" height="1043" alt="image" src="https://github.com/user-attachments/assets/6f3a973d-d6b7-413c-baae-c220ec886ca2" />








set -o errexit





<img width="705" height="1043" alt="image" src="https://github.com/user-attachments/assets/e1554167-2d95-488d-a30d-c563aa6609d0" />










<img width="753" height="1037" alt="image" src="https://github.com/user-attachments/assets/7f13fda6-56de-4a62-9683-17d337c91372" />











<img width="662" height="1037" alt="image" src="https://github.com/user-attachments/assets/5c73f9d4-444b-4f2a-9175-921cdba68b15" />










## 30. Changing PATH Permanently 




<img width="813" height="585" alt="image" src="https://github.com/user-attachments/assets/35de618e-2867-4827-bb27-f7754e955e9d" />










<img width="755" height="295" alt="image" src="https://github.com/user-attachments/assets/7daa6355-2a4f-4681-8593-75c9c9036f31" />










## 31. Reading Environment Variables



<img width="785" height="1045" alt="image" src="https://github.com/user-attachments/assets/1424e2fc-e063-4ee3-bdb2-6210050cc079" />


 






<img width="750" height="1037" alt="image" src="https://github.com/user-attachments/assets/615911fa-8fc5-4a72-976e-9d43dbf77d45" />











<img width="697" height="1044" alt="image" src="https://github.com/user-attachments/assets/78700aa6-a9cd-4cf4-8803-90e1543ae09a" />











<img width="632" height="1045" alt="image" src="https://github.com/user-attachments/assets/83751487-77fa-4cc1-9601-576df98f8962" />







## 32. Standard Environment Variables 



<img width="790" height="1041" alt="image" src="https://github.com/user-attachments/assets/b8484731-2558-4253-aa23-9edd5a23a5ff" />










<img width="746" height="1047" alt="image" src="https://github.com/user-attachments/assets/f124234c-2f99-4e7d-a813-0da163dcc912" />













<img width="719" height="1041" alt="image" src="https://github.com/user-attachments/assets/68e070d2-dd55-4605-862b-275f77630c67" />












<img width="1897" height="999" alt="image" src="https://github.com/user-attachments/assets/d20c7e0e-3d31-427a-8236-d407872b0163" />









## 33. File operators 



<img width="908" height="1032" alt="image" src="https://github.com/user-attachments/assets/7b1c0501-2fde-4435-8be4-51542c273422" />












<img width="797" height="1046" alt="image" src="https://github.com/user-attachments/assets/97a2a14f-d016-467f-b9ab-4468638da4f8" />











## 34. Writing Files 





<img width="968" height="1039" alt="image" src="https://github.com/user-attachments/assets/11f152b4-6556-4885-a338-7cb6eee5f46d" />












<img width="943" height="1046" alt="image" src="https://github.com/user-attachments/assets/480f529f-1e20-4d67-9989-cbbbbe93ea6f" />









35. File checksums






<img width="879" height="1048" alt="image" src="https://github.com/user-attachments/assets/89588020-bc0f-475f-ae86-6ee640af05cf" />











<img width="1031" height="1046" alt="image" src="https://github.com/user-attachments/assets/db4665fe-eabf-45b2-9983-6e0213ca47fa" />















<img width="849" height="1039" alt="image" src="https://github.com/user-attachments/assets/033c4b90-6986-4f8f-9de8-f16fcd888d87" />










<img width="893" height="1047" alt="image" src="https://github.com/user-attachments/assets/b7eef48f-f685-49b3-a70b-9463b3f5ea05" />



































