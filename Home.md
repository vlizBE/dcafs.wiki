Welcome to the dcafs wiki!
dcafs = data collect alter forward store

## Collect
* Using [Netty](https://netty.io/) to allow to collect from TCP and UDP servers
* Using [jSerialComm](https://fazecast.github.io/jSerialComm/) to collect from to serialports/tty.
* Using [DioZero](https://github.com/mattjlewis/diozero) to collect from I2C and SPI chips.
* Using [Eclipse Paho](https://www.eclipse.org/paho/) to collect from an MQTT broker
* Using [Eclipse Tyrus](https://eclipse-ee4j.github.io/tyrus/) to collect from a Websocket server (still to integrate)

Now that data has been collected, it needs to be altered to suit the next steps

## Alter

* Apply edits to the ascii based data, see [TextForward](Textforward) 
  * Remove/replace/append characters 
  * Change the order of delimited values 
  * ...
* Apply arithmetic operations see [MathForward](MathForward)
  * Allows for addition, substraction, multiplication, division (and remainder), power following the rules

## Forward
* Either to a straight forward eg. data arriving on serialport is forwarded to a tcp port
* Do a filtered forward eg. i don't want the GPGGA from the GPS but do want all the others, see [FilterForward](filterforward)
* Combine multiple ports eg. make an nmea multiplexer
* ...

## Store
* All raw data is stored in log files using [Tinylog](https://tinylog.org/v2/)
* SQLite is an option for a local filebased database
* Supported database servers are : MariaDB, MySQL, influxDB and MSSQL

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