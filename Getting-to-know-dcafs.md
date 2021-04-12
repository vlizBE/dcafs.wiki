## Introduction
The purpose of this (probably in the end very long) page is to slowly introduce the different components in dcafs and how to use them.
The basis will be interacting with a dummy sensor that simulates rolling a d20 (a 20 sided die). Do note that that practicallity isn't the mean concern, showing what is (or isn't) possible is.

The dummy sensor is in fact just dcafs running a purpose made settings.xml and script, nothing in the source code was altered to make it possible so it should be independent of the version used, at the time of writing the version was 0.8.3.
How the dummy works will not be explained on this page (well, maybe at the end in an addendum or such but it's not a priority). Only thing that matters for now is that it's running a TCP server on port 4000.

>Note: This guide assumes Java and a telnet client have been installed already.

To start of with a glossary:

* stream: tcp/udp/serial connection that can receive/transmit data
* source: any possible source of (processed) data
* command: a readable instruction that can affect any part of the program
* label: a designation used by a worker thread to determine how to process the data eg. label system means the data is a command
* writable: a reference to a target, this is given to a source to send data from it
* datagram: an object containing the raw data and metadata like label, writable etc
* forward: an object that receives data from a source, does something with it and then gives it to a writable

## Setup & startup
1. Download latest version of decafs from the releases.
1. Extract it to a working folder, make a copy of it and rename that one to dummy
1. Download the dummy-sensor package from the releases.
1. Extract the content into the dummy folder (eg. settings.xml should be on the same level as the .jar)
1. Start both the regular and dummy dcafs (double click on their respective .jar files)
> Note: Dummy can be accessed via telnet if needed, it's on port 22 instead of the standard 23. DCafs refuses to start if there's a telnet active on port 23 to prevent duplicate instances running.


## Interacting with dummy

Connect to the 'fresh' dcafs telnet session (localhost:23).

A normal first steps would suggest typing `help` which would result in the screen below:
[[images/helpCmd.jpg]]

For the sake of consistency, we'll follow the same suggested steps.

### 1. Connect to a datasource  
The datasource is a TCP server so as suggested, `ss:?` this will give a lot of information but the only line interesting now is:  
`ss:addtcp,id,ip:port,label` which connects to a tcp server.  

For this example this becomes `ss:addtcp,dice,localhost:4000` (the label is optional).  
You should see _Trying to connect..._ as the reply.

To check if there's actually a connection made, use `st` to see the current state of dcafs, this will give a lot of info including a section about streams, that should look like this.

>Streams  
>TCP [dice|void] localhost/127.0.0.1:4000        870ms [-1s]  

If there's something wrong there are three options:
* **NC** at the front, means Not Connected
* **!!** at the front, means no data was received in the chosen window
* **No data yet** at the end, means that no data has ever been received since the connection was made

To explain the whole line:
* TCP : It's a TCP connection
* [dice|void] : The ID is dice and the label is void
* localhost/127.0.0.1:4000 : The hostname is localhost, IP is 127.0.0.1 and we connected to port 4000
* 870ms : It has been 870ms since the last message was received
* [-1s] : The stream is never considered idle, the term used for this period is ttl or 'Time to live'

Some things can be changed via command. For this,there's the alter command `ss:alter,id,ref:value`.  
Some examples:  
* `ss:alter,dice,ttl:3s` would change the ttl for the connection to 3 seconds, do note that 3000ms is also allowed (so is 1m or 1h etc)
* `ss:alter,dice,eol:cr` would change the eol (end-of-line) characters to carriage return (\x13 would also be accepted)
* `ss:alter,dice,label:newlabel` would change the label of the stream to newlabel

There are more, but those are the most commonly used. 
All of the above (starting up, connecting to a stream) generated a settings.xml that looks like this (without some of the comments):
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<das>
  <settings>
    <mode>normal</mode>
    <!-- Settings related to the telnet server -->
    <telnet port="23" title="DAS"/> <!-- The telnet server is available on port 23 and the title presented is DAS
  </settings>
  <streams>
    <!-- Defining the various streams that need to be read -->
    <stream id="dice" type="tcp">
      <eol>crlf</eol> <!-- Messages should end with \r\n or carriage return + line feed -->
      <address>localhost:4000</address> <!-- In the address, both ipv4 and hostname are accepted IPv6 is wip -->
    </stream>
  </streams>
</das>
```
Everything in a stream node can be altered without restart, except the ID. To reload after changing something use `ss:reload,id` or in this case `ss:reload,dice`.

### 2. Look at the received data

To see the data as it's coming in, use the `raw:streamid` command, so `raw:dice`.  
Result could be (highly unlikely, because its random):
```
d20:9
d20:3
d20:7
d20:19
d20:12
```
To stop this constant stream of data, send two empty commands (so press enter twice).

The used `raw:dice` is also the source command, so will be used again later in other use cases.
> Note: By default all data received (but not send) is stored in .log files that can be found in the raw subfolder.

### 3. Store the last value in memory

For now nothing actually happens, we store the data from the dummy sensor but that's it. To actually keep the last value in memory there are two options, but for now we'll stick to the easiest one namely **Generics**.

For a full list of all the related commands use `gens:?`, read about the `gens:addblank,id,format` command we'll be using next.
So now we need an id and the format. Lets take 'dice' again as id and the format is si because we **s**kip the first part (d20) and the result is **i**nteger.  
So the command is `gens:addblank,dice,si` and this resulted in the following node added to the settings.xml.  

```xml
  <generics>
    <generic delimiter="," id="dice" table="">
      <integer index="1">.</integer>
    </generic>
  </generics>
```
For now the delimiter is wrong and no name was given yet to the received integer.  
So change it:
```xml
  <generics>
    <generic delimiter=":" id="dice" table="">
      <integer index="1">rolled</integer>
    </generic>
  </generics>
```
And then use `gens:reload` to apply the changes.
>Generics:  
> dice has delimiter ':'  
> \> At [1] get a INTEGER called rolled  

Now the stream needs to use this generic, that's with the earlier mentioned `ss:alter,dice,label:generic:dice`.  
You could check this with `st` or go straight with `rtvals`.  
>rolled : 4.0

Rtvals are always double precision, even if the value is an integer.

### 4. Store the last value in a database

The code doesn't differ much between SQLite and a server, so we'll go with SQLite.  
For a full list of database related commands, use `dbm:?`
The one we are interested in now is `dbm:addsqlite,id,filename`, filename is optional and the default is  id.sqlite inside the db subfolder.  
So `dbm:addsqlite,diceresults`  
>Created SQLite at db\diceresults.sqlite and wrote to settings.xml  
And indeed in the settings.xml (with some added comments)  
```xml
    <databases>
      <sqlite id="diceresults" path="db\diceresults.sqlite">        
        <setup batchsize="30" flushtime="30s" idletime="-1"/>
        <!-- batchsize means, store x queries before flushing to db -->
        <!-- flushtime means, if the oldest query is older than this, flush to db -->
        <!-- idletime means, if the connection hasn't been used for x period, close it or never if -1 -->
      </sqlite>
    </databases>
```
Next the database needs a table to store the results `dbm:addtable,id,tablename,format`
This will be `dbm:addtable,diceresults,d20s,ti`
* id is the one from the database
* the tablename will be d20s
* the format of the columns is a timestamp column (auto-filled) and an integer (for the result)

The resulting changes to the xml, with filled in columnnames:
```xml
    <databases>
      <sqlite id="diceresults" path="db\diceresults.sqlite">
        <setup batchsize="30" flushtime="30s" idletime="-1"/>
        <table name="d20s">
          <timestamp alias="">timestmap</timestamp> <!-- columnname -> timestamp -->
          <integer alias="">rolled</integer>  <!-- columnname -> rolled -->
        </table>
      </sqlite>
    </databases>
```
And to apply this `dbm:reload,diceresults`.  
You can check this with `dbm:tables,diceresults`  
>Info about diceresults  
> Table 'd20s'  
>\> timestamp TEXT (alias=d20s_timestamp)  
>\> rolled INTEGER (alias=d20s_roll)  

And `st` also got updated
> Databases  
> diceresults : db\diceresults.sqlite -> 0/30 (NC)

So now there's a database ready (check the earlier given path if you don't believe me).  
In order to actually get data in it, the generic must know about it. Given that there's no command for that yet, the only way is to go back to the xml and change
```xml
 <generic delimiter=":" id="dice" table="">
 <!-- to -->
<generic delimiter=":" id="dice" dbid="diceresults" table="d20s">
<!-- Note: dbid can contain multiple id's separated with , but the table structure must match.
           As such, it's easy to have a sqlite as backup for a server without any additional code  
-->
```
Then reload the generic with `gens:reload`. That's it.  
To check if something is actually happening, check `st` again and you'll see that it's no longer 0/30 (NC) and the sqlite is slowly getting bigger.

Something else changed in the background, try `rtvals` again.  
>rolled : 17.0  
>d20s_rolled : 4.0

The tablename was appended to make a difference if you might end up with multiple dies (or temperatures etc). 
This is caused by the 'alias' functionality and will be explained shortly.

