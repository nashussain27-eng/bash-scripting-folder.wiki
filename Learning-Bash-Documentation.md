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









