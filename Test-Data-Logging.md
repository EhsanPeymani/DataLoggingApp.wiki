I have created a SV library named _Test_ which contains 2 double variables: _Var1_ and _Var2_. The library has been deployed and initialized. 

I have created a CSV format database (with semicolon as delimiter) using the data logging application.

There is an emulator.vi in /test folder. The emulator requires the path to the database. It works with most used data types such as int32 and double. It writes random number on the shared variables. The emulator assumes that the SVE in on local machine.

[![P10.png](https://s33.postimg.cc/rwktp2tn3/P10.png)](https://postimg.cc/image/jebdkqn4b/)

I run the emulator. 

In the data logging application, I set the name of the log file to _Test1_, and press _Record_. Viewing the  

This image is the result when the sampling rate is 100msec. 

[![P11.png](https://s33.postimg.cc/bmunm6b9b/P11.png)](https://postimg.cc/image/pgj0b83uj/)

I repeated the test but changed the sampling rate to 1sec. 

[![P12.png](https://s33.postimg.cc/p6g35xrkf/P12.png)](https://postimg.cc/image/q8q9ohadn/)

Everything looks as expected.