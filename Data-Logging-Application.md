The main objective of this application, called Data Logging Application, is to store data (online while they are generated) in a TDMS file so that one can view data at the later stages. This application is capable of storing data available on the National Instrument Shared Variable Engine (NI SVE). Transferring data from other sources to NI SVE, for example using OPC clients, you can record data from other resources.
 
Along with this application, “Data Viewer”, which is an independent application, is delivered (I hope I can finish it soon). Data Viewer allows you to view and plot logged data while or after recording.

[![icon.png](https://s22.postimg.cc/mk94xx17l/icon.png)](https://postimg.cc/image/vf9z8fpzx/)

### User Interface
Here is a picture of the user interface.

[![image.png](https://s33.postimg.cc/i9fw5uej3/image.png)](https://postimg.cc/image/xi5tjm87f/)
## Main Features
* Stand-alone application that can be executed on an independent PC - no need to be on a computational PC
* Storing data in a binary-size file (of TDMS format) that is readable in other applications such as Excel, MATLAB, Python and LabVIEW
* Capable of storing data of 36 data types
* Storing data with timestamp and adjustable sampling frequency (rate)
* Storing data in a rich documented file with possibility of adding attribute and tracking appendices
* Viewing and plotting stored data on-line (while logging) and off-line – using Data Viewer application
* Automatically saving and restoring data logging setting as customizable projects
* No need for additional hardware – The sole piece of hardware required is a PC

## System Requirements
* Windows 7 or higher
* Minimum 2GB RAM
* NI Run-time Engine 2014 (if installer is used it will be installed automatically)

## Supported Data Types
The data logging applications supports 36 data types including scalars, 1-dimensional, and 2-dimensional arrays. You can find supported data types for data logging in Table 1 in the user guide.

To give you a brief overview, it can store scalars as well as 1 or 2 dimensional arrays of the following data types: boolean, int/uint(8,16,32,64 bits), single-precision(32 bits) or double precision(64 bits) floating point and string. 

## A Quick How-To Start
To start with logging, follow the instruction below:

0.	Set the locations for the TDMS log file and the database file. If the database for a selected library is not available, the application can make a base database for data logging
1.	Select the file name.
2.	Initialize the application. Deployed Libraries are then shown.
3.	Select one deployed library.
4.	Check the database status. If the database is available, skip step 5.
5.	Create database. This is disabled if the database is available.
6.	Select a deployed library and variables that you want to log.
7.	Set the sample rate and the server name. 
8.	(Optional) Add more information to the log file.
9.	Start recording.
10.	Stop recording when you want. The logged file is found in the location you specified in step 0. 

[![image.png](https://s22.postimg.cc/qzw5h5nmp/image.png)](https://postimg.cc/image/uw9hd58m5/)


***


# Some Cool Facts
Here, I would like to pinpoint some cool features of this application. 
To get to know the entire features, you need to have a look at the user guide either in /support/documentation or after installation using menu: Help -> User Giude

## System Tray
In development, there are occasions that you need to have many windows open. Some applications like a data logging application, can run in background and you do not need to see them. Actually, I personally like to free up space in the windows task bar if I am logging data for long time, and make the screen look neater.

Minimizing the application will place the icon in system tray. Double clicking the system tray icon you will get the UI back at the screen. 

You can disable the system tray feature using menu: View -> System Tray    

[![image.png](https://s22.postimg.cc/s1g5bdse9/image.png)](https://postimg.cc/image/i454ibksd/)

## Processes and Database
The data logging relies on a database which contains information for the selected variables. This is to have faster logging. The database holds the name and data type for each selected variable.

Database is not more than a text file saved as csv or an excel sheet. 

The database templates are found using the menu bar: Help -> Database Template

The application warns you if a database cannot be found for the selected deployed library (process). 
To facilitate making a database, you can simply press _Create Database_. This will create a database for **all** variables in the designated folder as specified in the folder settings.

**Note**: In case of a change in the deployed library, you can recreate the database using menu: _Tools -> Database -> Replace the existing database_. 

**Datebase format** can be xlsx or csv. It can be specified using menu: _Settings -> Advanced Settings -> Database Type_. Also, you can specify the delimiter for the csv format using _Settings -> Advanced Settings -> CSV Delimiter_.  

**Note**: The database idea will be important when you realize that you can create the library using SV Creation Wizard when you have the database ready. Then, maintaining shared variable list and logging is done using a single database.     

### Only one process to log:
One of the limitations of the application is that you can selected variables from one deployed library. A solution to log from several processes that can be deployed on different servers is to create one new library and bind variables to those that you want. 

This is possible to do using the database. See the templates for the database using the menu bar: Help -> Database Template