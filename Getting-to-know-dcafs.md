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
1. Download latest prerelease version of decafs from the (releases)[https://github.com/vlizBE/dcafs/releases].
1. Extract it to a working folder, make a copy of it and rename that one to dummy
1. Download the [Diceroller](examples/Diceroller.zip) package
1. Extract the content into the dummy folder (eg. settings.xml should be on the same level as the .jar)
1. Start both the regular and dummy dcafs (double click on their respective .jar files)
1. A settings.xml should be generated (in the regular folder), open it with an editor which updates on external changes (fe. notepad++)
> Note: Dummy can be accessed via telnet if needed, it's on port 22 instead of the standard 23. Dcafs refuses to start if there's a telnet active on port 23 to prevent duplicate instances running.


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
            <!-- alias will be explained later -->
        </table>
      </sqlite>
    </databases>
```
To apply this `dbm:reload,diceresults`.  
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

The tablename was appended to make a difference if you might end up with multiple dice (or temperatures etc). 
This is caused by the 'alias' functionality and will be explained shortly.

#### Alias

This was introduced so that multiple generics can fill a single table. Suppose there's also a GPS connected to the logger, then
this might have the following generic
````xml
    <generic delimiter=":" id="gps">
        <real index="1">longitude</real>
        <real index="2">latitude</real>
    </generic>

<!-- Then the table will look like this -->
<table name="d20s">
    <timestamp alias="">timestmap</timestamp> <!-- empty alias means tablename is prepended -->
    <real alias="longitude">longitude</real>
    <real alias="latitude">latitude</real>
    <integer alias="">rolled</integer>   
</table>
<!-- Or if it would have its own table like -->
<generic delimiter=":" id="gps" dbid="diceresults" table="gps">
    <real index="1">longitude</real>
    <real index="2">latitude</real>
    <text index="3">timeoffix</text>
</generic>
<!-- Then the table becomes -->
<table name="d20s">
    <timestamp alias="">timestmap</timestamp> <!-- empty alias means tablename is prepended -->
    <real alias="gps_longitude">longitude</real>
    <real alias="gps_latitude">latitude</real>
    <integer alias="">rolled</integer>
</table>
````
### 5. What if...

This section will make small changes to the previous setup, mainly to show small variations. 

#### Periodic SQLite?

It's called rollover (db rolls over to the next), the command for it `dbm:addrollover,id,count,unit,pattern`.  
* id is the SQLite id
* count is the amount of unit to rollover on
* unit is the time period of the count, options are minute, hour, day, week, month, year
* pattern is the text that is added in front of .sqlite of the filename allows for datetime patters.

So as an example a monthly rollover: `dbm:addrollover,diceresults,1,month,_yyyyMM` will result in.  
To apply it: `dbm:reload,diceresults` (but note that you'll lose the queries in the buffer)
```xml
    <databases>
      <sqlite id="diceresults" path="db\diceresults.sqlite">
        <rollover count="1" unit="month">yyyy_MM</rollover>
        <setup batchsize="30" flushtime="30s" idletime="-1"/>
        <table name="d20s">
          <timestamp alias="">timestmap</timestamp> 
          <integer alias="">rolled</integer>  
        </table>
      </sqlite>
    </databases>
```

#### Using a database server?

Going back to the `dbm:?` command, its shown that database servers are also an option.  
Let's take MariaDB as an example: `dbm:addmariadb,id,db name,ip:port,user:pass`  

Suppose:
* give the id diceserver
* it's running on the same machine and using default port (then you don't need to specify it)
* It has a database with the same name as the sqlite one made earlier
* Security isn't great and user is admin and pass stays pass

The command becomes`dbm:addmariadb,diceserver,diceresults,localhost,admin:pass`  
Which in turn fills in the xml.  
> Note: Attributes are sorted, that's why it's first pass and then user...
````xml
<databases>
    <server id="diceserver" type="mariadb">
        <db pass="pass" user="admin">diceresults</db>
        <setup batchsize="30" flushtime="30s" idletime="-1"/>
        <address>localhost</address>
    </server>
</databases>
````
All the rest is the same as the SQLite. (meaning adding the table and using the generic with the new dbid)

### Nothing happens or something goes wrong?

Congratulations, you found a bug! Or made a typo...  
Incase of the first, check the subfolder 'logs' it should contain a dated errorlog and a single info.log. Both might give a hint on what went wrong. 
If this doesn't help, create an issue about it (and maybe attach those logs) and i'll look into it.

### 6. Altering the raw data

#### FilterForward
There's very little to filter... unless you want to cheat! (in a way to obvious way)   
Start with the command `ff:?` to get more info on the options.  
So filtering is based on rules, `ff:rules` might contain something to cheat with.  
Given how the data looks, choices are limited...  
> minlength -> The minimum length the message should be    

Lets use that to claim we never roll below 10, the command to add a simple filter `ff:addshort,id,src,rule:value`.  
We'll use `ff:addshort,cheat,raw:dice,minlength:6`  
The filter will be named 'cheat', will get the data from 'raw:dice' and has the rule of minimum 6 characters.  
Now type `filter:cheat` to see the result. If you don't see anything, it either doesn't work, or the rolls are really unlucky.  
You could open a second telnet session and use `raw:dice` to see the actual results.

To use these values instead of the raw ones, we need to do two things:
1. Remove the label from the raw stream, so the generic no longer gets it `ss:alter,dice,label:void`.  
1. Add the label to the filter, so the generic gets the 'filtered' data `ff:alter,cheat,label:generic:dice`.  

Below is how the xml will look.
````xml
<filters>
    <!-- Some info on what the cheat filter does -->
    <filter id="cheat" label="generic:dice" src="raw:dice" type="minlength">6</filter>
</filters>
````

Now when you check the rtvals or the database, results below 10 shouldn't appear anymore. But in the database, it might
be obvious that there are gaps... this could be fixed but that's for another section.

> Note: For now, a message much comply with all filters. The only exception to that rule is startswith, you can add multiple
> of those in a single filter and they will be or'd instead.
 
This is a really short intro into FilterForward, check the dedicated wiki page for more. ( at some point)

#### MathForward

So we managed to cheat, but it's way to easy to spot, so we'll make it harder...
First we'll add another filter that keeps the ones below 10 `ff:addshort,lowroll,raw:dice,maxlength:5`

Next issue the command `mf:?` to get an overview on the MathForward. This component allows to apply mathematical formulas
on any part of the received data. 

There's no short way (like filter) yet. So start with `mf:addblank,id,source` this becomes:  
`mf:addblank,improve,filter:lowroll`  
The new math is called improve. We'll improve the data from the newly created filter lowroll.  
Below is how it will look in xml.  
````xml
  <maths>
    <!-- Some info on what the improve math does -->
    <math delimiter=";" id="improve" src="filter:lowroll">
      <!-- Operations go here, possible types: complex (default) ,scale -->
    </math>
  </maths>
````
Just like the filter, we'll need to alter the delimiter first:
1. With a command `mf:alter,improve,delim::` (delimiter:: would have worked to)
2. Altering the xml and reloading the math with `mf:reload,improve`

Ok so now the math should get the data and be able to split it properly. You could use `math:improve` to see that this
matches the filter output, but nothing changed yet. 

Next up is added an operation to it with `mf:addop,id,op` op is the formula that you want to apply to the split data. 
Do note that like java, the first element has index 0. So i0=d20 and i1=roll
So let us cheat a little and increase all values with 5: `mf:addop,improve,i1=i1+5`.

So now if we use `math:improve` and `filter:cheat` you should see an update every second and never a value below 6.
Just like filter, to make sure our cheats are also stored in the database, alter the label 
`mf:alter,improve,label:generic:dice`.  
As a reminder, send two empty commands to stop the rolls from appearing. 

Now the final xml node should look like this:
````xml
  <maths>
    <!-- Some info on what the improve math does -->
    <math delimiter=":" id="improve" label="generic:dice" src="filter:lowroll">
      <!-- Operations go here, possible types: complex (default) ,scale -->
      <op index="1">i1+5</op> <!-- the result of the operation is stored at index 1 -->
    </math>
  </maths>
 ````
Some extra info on maths:
* There's no limit to the amount of op's
* The op's are executed in order, so if the first one alters index 1 the next one will use the updated value
* Besides +, other supported ones are -,/,*,^ and %
* Brackets are allowed but not mandatory because it will follow the priority rules with the minor exception that % has
lower priority than / and * (who share priority). So 5+2*4 will be 13 and not 28.
* Both Scientific notation (15E2) and hexadecimal (0xFF) are allowed in both data received and op's.  

There's no function (yet) for logical operations in MathForward nor FilterForward, so that's it for cheating...
It still might be obvious that 1 to 5 never appear but there's little that can be done about that (for now).

#### TextForward
> Note: There's no command interface for this forward yet, everything needs to be done in the xml.

So currently the data looks like this 
>d20:15

Suppose we want to make this better readable.