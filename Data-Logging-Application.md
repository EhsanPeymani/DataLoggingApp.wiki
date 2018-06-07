The main objective of this application, called Data Logging Application, is to store data (online while they are generated) in a TDMS file so that one can view data at the later stages. This application is capable of storing data available on the National Instrument Shared Variable Engine (NI SVE). Transferring data from other sources to NI SVE, for example using OPC clients, you can record data from other resources.
 
Along with this application, “Data Viewer”, which is an independent application, is delivered (I hope I can finish it soon). Data Viewer allows you to view and plot logged data while or after recording.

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

