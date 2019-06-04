# Architecture of the library

The Hackberry library seems huge, but in fact it is structured to make each feature independent.
The lib is divided in 2 parts : 
* Drivers : Contains all independent features
* Routines : Contains function to link features between them

### Upsides
* Each feature can be expanded or enhanced without damaging others
* Much easier to maintain
* easier to understand than a spaghetti code
* Programs simpler to develop

### Downsides
* Requires some time to master the library in detail
* Requires more CPU load to run on a microcontroller
* You need to know object-oriented programming

### Diagram of the library

![Hackberry_Lib_Architecture](https://user-images.githubusercontent.com/26286587/58897846-98337a80-86f9-11e9-840f-5f345c431259.PNG)



