The aim of this document is to give a brief overview.

To start of with a glossary:
* stream: tcp/udp/serial connection that can receive/transmit data
* source: any possible source of (processed) data
* command: a readable instruction that can affect any part of the program
* label: a designation used by a worker thread to determine how to process the data eg. label sysem means the data is a command
* writable: a reference to a target, this is given to a source to send data from it
* datagram: an object containing the raw data and metadata like label, writable etc
* forward: an object that receives data from a source, does something with it and then gives it to a writable

## Collecting data

The basic entry point for data is a stream (there are others mqtt, i2c, ...).  
A stream:
 * is a source, because it provides the data received through the tcp/udp/serial interface
 * has a writable (exception to this is the udp client), because it allows data to be send over the tcp/udp/serial link
 * has a label, so the worker thread knows what to do with the received data

Because of this:
 * a stream can be the source, and the writable for another stream (linking streams)
 * a stream can control dcafs because it can have the label 'system'
 * a stream can be setup to echo data

For more information on streams, see streampool.
Other entry points for data are MQTT, I2C and SPI (and email).
For an overview of the whole source/writable/label interactions, a table will be made at some point...

## Altering data

Once data is made available either through a designated source (or label) it can be altered.
The main reason for altering data is to be able to write it to a database. Because data is received, altered and then passed to the next step, this is done by forwards.

There are currently three:
* [Filter](filterforward), which can remove lines from the data based on rules (eg. startswith ... )
* [Math](mathforward), which does mathematical operations on the data (eg. multiply to convert m to cm)
* [Editor](textforward), which does text edits on the data (eg. remove all 0's)

These three combined are used to get the data in a simple delimited format.
Just like streams, forwards can work with labels.

## Storing data

### In memory
Now that data is in the preferred format it should be kept in memory.
The main label responsible for this is [generic](generics). This allows for delimited data to be converted to an array of doubles/strings
which in turn are stored as 'rtval' or remain text and stored as 'rttext'. Just like stream and forward, rtval and rttext 
are sources. The generic will map a value to a rtval/rttext reference.  

Once this mapping is done, the data is available for other components.

### In a database

The earlier mentioned generic can act as a trigger for an insert query, this will gather all needed data from
the rtval/rttext collection based on the database table and give it in the form of a prepared statement.
