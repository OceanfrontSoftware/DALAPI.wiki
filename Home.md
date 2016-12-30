Clone and open the solution in VS 2012 or later. I included a Lib folder in the GitHub repo, and you may need to add these to your Bin folder and add them as references - sometimes nuget doesn't get these references. Set DalapiWindowsClient as the startup project, and run the solution. 

# WHAT IS DALAPI
Dalasi stands for Data Access Layer Application Programming Interface. It is a windows program that reads a sql server database schema to generate c# classes for running CRUD operations on the tables and views. These include the basic create, update, and delete, as well as any number of select operations. A select is automatically generated to select * from table and called GetAll. A GetByPK operation is also included to get by the primary key. Any index you add to the table will also result in a method on the c# class. These classes execute stored procedures, which are also generated and executed on the server by Dalapi. 

Two common c# class files are also generated - Data Common and Safe Reader. Data Common handles the actual sql command execution used by every generated c# class file. Safe Reader is an IDataReader that reads the data into memory and closes the connection instead of the SqlDataReader which keeps the connection open until explicitly closed by the DAL. Safe Reader does not support Lazy Loading in favor of simplicity. This does put some limits on what Dalapi can do, namely how much data it can load into memory before crashing. Performing a GetAll operation on a large table would be a bad idea. 



# SETUP A PROJECT

Once you run the app, you will need to add a new Solution, so click New. 

## Solution Details screen
Solution Name - the name you want to show in the dropdown
Author - your name
Root Namespace: the default namespace for the generated c# classes
Output Folder: where the c# class files will be written (the windows folder containing your DAL visual studio project)
DLL Path: where the dll will be generated if you choose to generate a compiled DLL 
Run SQL Scripts - check this box to automatically execute the sql stored procedure files that are generated (you want to check this one)
Compile DLL after generation - to compile the generated c# class files into a dll that can be easily transported (not recommended, buggy, plus you need source code)

Next click Change Database

## Database Connections screen
Shows a list of existing database connections, but you don't have any yet so click New.

## Connection Info screen
Connection name -  the name you want to show in the dropdown
The other fields are for connecting to the sql server database. You can get these values from sql management studio. 
once you enter the info, clic test connection. If it is successful, copy the Connection String using the button, and click save. 

Back on the Database Connections screen the new database has been added to the dropdown and selected, click Select. 
Back on the Solution Details screen click Save. 


# RUNNING A SOLUTION

After setup the solution is selected, click Load. From the dropdown select the dbo schema, tables will appear. Check the All Tables box and all tables will be selected, which is generally the way to go, unless you have a ton of tables and it starts going slow. 

Check the Run SQL Scripts after generating so that the database stored procedures will be updated. Then click Generate. A new message box show show saying the process finished successfully. 


# GENERATED CODE
The generator has created the c# and sql files in the folder you specified in the solution details. This would usually be the root folder for  c# project. Open that project, and include the generated c# files in the project. If you add new tables and run the generator again, you'll need to remember to include the files. 

The code is organized into DAL and DO folders. The DO folder is for Data Objects which represent a single row of data in a table. The DAL folder contains the data access logic methods. 

Once you added the DAL and DO folders to the project, and all the files in those folders, compile the project. 

Next, add a reference to the DAL project in the Business Logic project (BLL). The BLL classes you create to interact with your database will use the DAL project you generated. 