Welcome to the dcafs wiki!
dcafs = data collect alter forward store

I'm still building this wiki and it's far from complete (or in final form) as of 28 march 2021.

## Table of content

1. Introduction  
   A. [Overview](overview)   
   B. [Getting to know dcafs](Getting_to_know_dcafs)
2. Collect  
   A. [Streampool](streampool)    
   B. [MQTT](mqtt)  
   C. [I2C](i2cworker) 
3. Alter & Forward  
   A. [FilterForward](filterforward)  
   B. [MathForward](mathforward)  
   C. [TextForward](TextForward)  
4. Store  
   A. [Generics](generics)  
   B. [Valmaps](valmaps)  
   C. [DatabaseManager](databasemanager)  
5. Interact  
   A. [TaskManager](taskmanager)  
   B. [EmailWorker](emailworker)  
   C. [IssueHandler](issuehandler)  
6. Examples  
   A. Simple  
   B. Intermediate  
      * [Interacting with a I2C sensor and storing in a InfluxDB](https://github.com/vlizBE/dcafs/wiki/Example:-Logging-environmental-data-using-a-I2C-sensor-on-a-SBC)   
   C. Advanced  
6. Library features  
   A. MathFab  
   B. [XMLFab](xmlfab)  

## Collect
* Using [Netty](https://netty.io/) to allow to collect from TCP and UDP servers
* Using [jSerialComm](https://fazecast.github.io/jSerialComm/) to collect from to serialports/tty.
* Using [DioZero](https://github.com/mattjlewis/diozero) to collect from I2C and SPI chips.
* Using [Eclipse Paho](https://www.eclipse.org/paho/) to collect from an MQTT broker
* Using [Eclipse Tyrus](https://eclipse-ee4j.github.io/tyrus/) to collect from a Websocket server (still to integrate)

Now that data has been collected, it needs to be altered to suit the next steps

## What else?

All of the above is fairly standard for most Data Acquisition Software. What might set dcafs apart:
* Written in Java, so works on windows and linux (not tested on mac) but no java knowledgde required (but can be used as a library) 
* All setup, from connecting to a port to communicating with a source is defined in XML
* I2C is also an option for a data source, see [I2CWorker](I2CWorker)
* There's no GUI, all communication happens through telnet
* It comes with a scheduler that can connect to everything and issue commands just like telnet and respond to realtime data, see [TaskManager](taskmanager)
* It hosts a TCP server on which all the data is made available
* If it's possible through telnet, it can be done via email
* It can update itself via email (on linux)
* ...

## Some examples
Below is a list of examples, of various difficulty levels.

### Simple
These examples helps the first time user get familiar with how dcafs works
* todo

### Intermediate
With the knowlegde from the simple examples, below should be possible with the other wiki pages at hand for more indepth information. Meaning the things used are explained but not the full functionality of a component.
* [Logging the data from an environmental I2C sensor to an InfludDB](https://github.com/vlizBE/dcafs/wiki/Example:-Logging-environmental-data-using-a-I2C-sensor-on-a-SBC#introduction)

### Advanced
In contrast to the previous ones, these will just be the settings.xml with some comments.
* 