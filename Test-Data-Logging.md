I have created a SV library named _Test_ which contains 2 double variables: _Var1_ and _Var2_. The library has been deployed and initialized. 

I have created a CSV format database (with semicolon as delimiter) using the data logging application.

There is an emulator.vi in /test folder. The emulator requires the path to the database. It works with most used data types such as int32 and double. It writes random number on the shared variables. The emulator assumes that the SVE in on local machine.

I run the emulator. 

In the data logging application, I set the name of the log file to _Test1_, and press _Record_. Viewing the  