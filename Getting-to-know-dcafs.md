## Introduction
The purpose of this (probably in the end very long) page is to slowly introduce the different components in dcafs and how to use them.
The basis will be interacting with a dummy sensor that simulates rolling a d20 (a 20 sided die). Do note that that practicallity isn't the mean concern, showing what is (or isn't) possible is.  

The dummy sensor is in fact just dcafs running a purpose made settings.xml and script, nothing in the source code was altered to make it possible so it should be independent of the version used, at the time of writing the version was 0.8.3_N4.  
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
1. Download latest prerelease version of decafs from the [prereleases](https://github.com/vlizBE/dcafs/releases).
1. Extract it to a working folder, make a copy of it and rename that one to dummy
1. Download the [Diceroller](examples/Diceroller.zip) package
1. Extract the content into the dummy folder (eg. settings.xml should be on the same level as the .jar)
1. Start both the regular and dummy dcafs (double click on their respective .jar files)
1. A settings.xml should be generated (in the regular folder), open it with an editor which updates on external changes (fe. notepad++)
> Note: Dummy can be accessed via telnet if needed, it's on port 24 instead of the standard 23. Dcafs refuses to start if there's a telnet active on port 23 to prevent duplicate instances running.


## Interacting with dummy

Connect to the 'fresh' dcafs telnet session (localhost:23).

A normal first steps would suggest typing `help` which would result in the screen below:
[[images/helpCmd.jpg]]

For the sake of consistency, we'll follow the same suggested steps.

## A. Let's take it slow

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

For now nothing actually happens, we store the data from the dummy sensor but that's it. 
To actually keep the last value in memory there are two options, but for now we'll stick to the easiest one namely **Generics**.

For a full list of all the related commands use `gens:?`, read about the `gens:addblank,id,format` command we'll be using next.  

Generics will split the data according to the given delimiter, this creates an array of objects. The program needs to 
know what those objects are, so that is what the format is for.

So, for the command we need an id and the format.  
* Let's take 'dice' again as id
* the format is a concatenated string which will be **si** 
  * because we skip the first part (d20) => s(kip)
  * and the result is an **i**nteger. => i(nteger)  

Why bother with skip? That will become obvious in the xml result.    
So the command is `gens:addblank,dice,si` and this resulted in the following node added to the settings.xml.  

```xml
  <generics>
    <generic delimiter="," id="dice" table="">
      <integer index="1">.</integer> <!-- Without the skip, this index would have been 0 -->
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

Rtvals are always double precision, even if the value is an integer. So now we got an rtval with the name rolled and 
value 4.

Extra, you can get updates on specific rtvals using `rtval:name` so in this case `rtval:rolled`. This also supports
the * wildcard, so `rtval:roll*` or `rtval:*lled` should also work.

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
* the format of the columns is a timestamp column (auto-filled) and an integer (for the result) hence ti

The resulting changes to the xml, with filled in columnnames:
```xml
    <databases>
      <sqlite id="diceresults" path="db\diceresults.sqlite">
        <setup batchsize="30" flushtime="30s" idletime="-1"/>
        <table name="d20s">
          <timestamp>timestamp</timestamp> <!-- columnname -> timestamp -->
          <integer>rolled</integer>  <!-- columnname -> rolled -->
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

Don't mind the alias for now, will be explained later.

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
           The presence of the dbid attribute is also the reason for the database write, if only table
           is filled in, rtvals will be the same but no queries will be issued.
-->
```
Then reload the generic with `gens:reload`. That's it.  
To check if something is actually happening, check `st` again and you'll see that it's no longer 0/30 (NC) and the sqlite is slowly getting bigger.

Something else changed in the background, try `rtvals` again.  
>rolled : 17.0  
>d20s_rolled : 4.0

Here the earlier seen alias is returned. In order for the table to make the query alias and rtval name must match.  
Generics take this in account and that's why it will always append table name in front of the value name.  
Do note that the alias can be altered, but that will be used in the next chapter.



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
          <timestamp>timestmap</timestamp> 
          <integer>rolled</integer>  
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

#### Nothing happens or something goes wrong?

Congratulations, you found a bug! Or made a typo...  
If you suspect a bug, check the subfolder 'logs' it should contain a dated errorlog and a single info.log. Both might give a hint on what went wrong. 
If this doesn't help, create an issue about it (and maybe attach those logs) and i'll look into it.

#### I have a table and want the generic?

Sure, that's possible and might actually be easier in some cases.
It's explained the other way around because that explains the workings better (i think).

Suggest you have the database up and running, and the table d20s defined.
There's even a command for it  `gens:fromtable,dbid,dbtable,gen id(,delimiter)` delimiter is default ','.  
So in this case this would be `gens:fromtable,diceresults,d20s,dice,:`

This results in :
````xml
  <generics>
    <generic dbid="diceresults" delimiter=":" id="dice" table="d20s">
        <integer index="0">rolled</integer>
    </generic>
</generics>
````
Advantage is that you can't miss with the names, but still need to alter the indexes.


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

### 7. Summary

#### Repeating the glossary

* stream: tcp/udp/serial connection that can receive/transmit data
* source: any possible source of (processed) data
* command: a readable instruction that can affect any part of the program
* label: a designation used by a worker thread to determine how to process the data eg. label system means the data is a command
* writable: a reference to a target, this is given to a source to send data from it
* datagram: an object containing the raw data and metadata like label, writable etc
* forward: an object that receives data from a source, does something with it and then gives it to a writable

#### About dataflow

A major aspect of dcafs is the concept of source and writable. Source means 'it can provide data' while writable means 
'it can accept data'. Most components are both, when the raw data was provided to the filter, the stream was the source, and the filter the writable (which in turn became a source).  
Everytime you want to see data in telnet, that interface acts as a writable.   
Not that it matters for the user, but for example a filter will only request data from its source if it has a writable for the
filtered data. 

#### About commands
* For a general beginners aid, use `help`
* To get an overview of all the streams,databases and such, use `st`  
* If you want to collect data from TCP,UDP and serial, `ss:?`
  * Once you have this data, get it with `raw:id`
* If you have the data, but it needs filtering, `ff:?`
  * Once you have this data, get it with `filter:id`
* If (even after filtering) the data still needs some maths, `mf:?`
    * Once you have this data, get it with `math:id`  
* If you are happy with the data, store it in memory with generics, `gens:?`
  * The resulting data can be seen with `rtvals`
* For persistent storage in a database, `dbm:?`
  * The easiest way to keep track of this is by checking `st` and seeing the */30 go up (if down, increase buffer size)

For consistency's sake, a lot of subcommands are repeated. 
* `cmd:?` gives info on the command
* `cmd:list` gives a list of all the elements with some info (fe. `ff:list` will list all the filters)
* `cmd:addblank` will be the start of creation of a blank element
* `cmd:reload,id` will reload the element with that id

Bonus!
* There's a command `cmds` that list ALL available command just as if you'd do `cmd:?` for each one. It does support * 
  wildcard so `cmds:s*` should only give the ones starting with s.
* Using the up arrow (and seeing weird symbols in the telnet) and sending this, repeats the last command.

## B. Lets kick it up a notch

Now that we got the basics looked at, we'll expand on it. 

### 1. Interact with a stream

This previously was just connecting to a TCP server and getting the data from it. The actual absolute minimum:   
````xml
    <stream id="dice" type="tcp">   
      <address>localhost:4000</address>
    </stream>
````
So a lot can be omitted and then dcafs will just assume the default values (which are hard coded).  
It's up to the user to add these or not (if using the defaults).
````xml
<stream id="dice" type="tcp">
    <log>yes</log> <!-- by default, data is written to the raw logs, note that true/yes/1 are the same-->
    <label>void</label> <!-- by default, no label is active -->
    <ttl>-1</ttl>   <!-- by default, no ttl is active --> 
    <eol>crlf</eol> <!-- default end of line sequence is carriage return + linefeed -->
    <echo>false</echo> <!-- by default, data isn't looped back to the sender, note that false/no/0 are the same -->
</stream>
<!-- For a serial stream -->
<stream id="dice" type="serial">
    <serialsettings>19200,8,1,,none</serialsettings> <!-- by default, baudrate is 19200 with 8 databits,one stopbit and no parity -->
</stream>
````

So far we only received data from a stream, no transmissions yet.  
Sending data isn't anything special and certainly not 'kicking it up a notch' but the bit afterwards will be...

Send streams (or ss) to get a list of available streams, this will return a list with currently only **S1:dice**  
    * `S1:important` to send important to the dice stream  
    * `ss:send,dice,unimportant` to send unimportant to the dice stream

As always, this has a couple of extras...
* by default, the earlier defined eol is appended (so the first command actually send important\r\n)
* hexadecimal escape characters are allowed, so `S1:hello?` and `S1:hello\x3F` send the same thing
  * alternatively, `S1:\h(0x68,0x65,0x6c,0x6c,0x6f,0x3f,0xd,0xa)` would do the same thing, note that the eol sequence needs to be added manually
* ending with \0 will signal to dcafs to omit the eol sequence so `S1:hello?\0` won't get crlf appended.
* If you plan on transmitting multiple lines, you should start with `S1:!!` from then on, everything send via that
telnet session will have S1: prepended and thus be transmitted to dice. Sending `!!` ends this.   
  This feature can also be used to repeat a certain command over and over, because then it will just send the prepend part.

So now you know pretty much everything that is to know about manually sending data.

Let's put them to some use.  
Have two telnet sessions open:
* `raw:dice` running in one to see the rolls come in  
* send `S1:dicer:stopd20s` this should stop the d20 rolls to arrive in the first one

The dicer accepts more commands, to test them out first send `S1:dicer:!!` so that is prepended. 
* `rolld6` rolls a single 6 sided die
* `rolld20` rolls a single 20 sided die
* `rolld100` rolls a 100 sided die
* `stopd20s` stops the continuous d20 stream
* `rolld20s` starts the continuous d20 stream

(send `!!` to go back to normal)

Next up will introduce a triggered one which is also the final node for the stream. 
````xml
<cmd trigger="">data</cmd>
````
A stream can have multiple of these cmd nodes and there are a couple trigger options. 
* To send data
  * `hello` to send something when upon (re)connecting
  * `wakeup` to send something when the connection has been idle
  
Suppose we don't actually want to receive the d20s, but want a d6 every 5 seconds...
The xml needs to be altered to (because there's no command to add cmd nodes yet)
````xml
    <stream id="dice" type="tcp">   
        <address>localhost:4000</address>   
        <cmd trigger="hello">dicer:stopd20s</cmd> <!-- send the text to stop getting the d20s upon connecting -->
        <ttl>5s</ttl> <!-- because of no longer receiving data this will expire -->
        <cmd trigger="wakeup">dicer:rolld6</cmd> <!-- and a d6 will be asked because of the ttl -->
        <!-- After receiving the d6 result, after  5s another ttl trigger etc... -->
    </stream>
````
Then `ss:reload,dice` and d6 results should appear every 5 seconds.  
Just to be sure, this is not the proper way to handle this situation and just serves to show the functionality.  
This should actually be done using the TaskManager, but that's for a later section. Do note that dicer is actually 
a taskmanager running on dummy...

The cmd node has three more triggers, but those are for issuing commands instead of sending data.
* `open` executed if on a (re)connection
* `idle` executed when the ttl is passed
* `close` executed when it's closed

We already mentioned that the dummy can be shutdown with S1:sd, let's use that to cause a chained shutdown...  
1. First restart the dummy, don't start the regular one yet
1. open a telnet connection to the dummy on port 24
1. Send `raw:dummy` (in the dummy session) to notice the updates stopping
1. Alter the xml for the regular one
````xml
    <stream id="dice" type="tcp">   
        <address>localhost:4000</address>   
        <cmd trigger="hello">dicer:stopd20s</cmd> <!-- send the text to stop getting the d20s upon connecting -->
        <ttl>10s</ttl> <!-- because of no longer receiving data this will expire -->
        <cmd trigger="wakeup">sd</cmd> <!-- and a d6 will be asked because of the ttl -->
        <cmd trigger="close">sd</cmd>
    </stream>
````
5. Start the regular one and open a telnet connection on port 23
1. Shortly after no more updates will appear in the dummy session   
1. After about 10 seconds it will close and shortly after the regular one 

Again this is purely to show the functionality, every command that can be issued through telnet can be used this way.  
For example,the two nodes below have exactly the same end result:
````xml
<cmd trigger="open">ss:send,dicer,hello!</cmd> <!-- execute ss:send,dicer,hello! on connectino established -->
<cmd trigger="hello">hello!</cmd> <!-- send hello! on connection established-->
````
Problem is that giving actual useful examples is hard because it involves components not seen yet...  
* command a taskmanager to do something on opening or closing a connection (and something is an understatement)
* email someone on connection loss or gain
* send data to one device if another one is idle
* ...

But I think that it's clear what it can be used for...?

### 2. Generics and databases revisited

What was shown so far was when there's a simple one-to-one relationship with a table and a generic.  
Which is the easiest situation, for which below suffices (but could still be improved).
````xml
  <databases>
    <sqlite id="diceresults" path="db\diceresults.sqlite">
      <setup batchsize="30" flushtime="30s" idletime="-1"/>
      <table name="d20s">
        <timestamp>timestamp</timestamp>
        <integer>rolled</integer>  
      </table>
    </sqlite>
  </databases>
  <generics>
      <generic delimiter=":" id="dice" dbid="diceresults" table="d20s">
          <integer index="1">rolled</integer>
      </generic>
  </generics>
 ````
Often it won't be that easy or straightforward...

#### What if the table isn't filled with a single generic?

We'd want to kow where we rolled the 20's, so let's store the position received from a gps.  
We won't bother with how we got the data into the gps generic, let's just assume it does.  

Earlier we saw that the presence of the dbid attribute is wat actually triggers a database insert. So this should be omitted 
in the gps generic.

````xml
  <databases>
    <sqlite id="diceresults" path="db\diceresults.sqlite">
      <setup batchsize="30" flushtime="30s" idletime="-1"/>
      <table name="d20s">
        <timestamp>timestamp</timestamp>
        <real>latitude</real>
        <real>longitude</real>
        <integer>rolled</integer>
      </table>
    </sqlite>
  </databases>
  <generics>
      <generic delimiter=":" id="dice" dbid="diceresults" table="d20s">
          <integer index="1">rolled</integer>
      </generic>
      <generic delimiter="," id="gps" table="d20s">
        <real index="1">longitude</real>
        <real index="2">latitude</real>
      </generic>
  </generics>
 ````
What will happen:
 * when the dice generic is called (and the data processed)
   * it will trigger the database to create an insert 
   * this will cause the table to look in the rtvals collection for matching values
   * if everything is found (so d20s_rolled,d20s_latitude,d20s_longitude) a statement will be build
   * the statement will be put in the buffer
* when the gps generic is called (and the data processed)
  * d20s_longitude and d20s_latitude will be updated in the rtvals collection

If the gps generic should be the trigger, just move the dbid to it. If both generics have the dbid attribute, both will 
trigger a database insert. 
> **Note:** This is important if a device sends multiple data lines that are processed by multiple generics, if the first message
> triggers the insert, this will be using 'old' data because the following messages weren't processed yet.  
> An example would be a GPS, this sends ZDA (timestamp), GGA (position) and VTG (speed) if the order is ZDA,GGA,VTG then 
> the VTG generic should be the trigger!

#### What if position should also be written to a table?
Suppose the database changes to this
````xml
    <sqlite id="diceresults" path="db\diceresults.sqlite">
      <setup batchsize="30" flushtime="30s" idletime="-1"/>
      <table name="d20s">
        <timestamp>timestamp</timestamp>
        <real>latitude</real>
        <real>longitude</real>
        <integer>rolled</integer>
      </table>
      <table name="rtk">
        <timestamp>timestamp</timestamp>
        <real>latitude</real>
        <real>longitude</real>
      </table>
    </sqlite>
````
This won't work because there's no rtk_latitude nor rtk_longitude in the current rtvals collection which the rtk table needs.
Here is where the alias comes in.
````xml
    <sqlite id="diceresults" path="db\diceresults.sqlite">
      <setup batchsize="30" flushtime="30s" idletime="-1"/>
      <table name="d20s">
        <timestamp>timestamp</timestamp>
        <real alias="rtk_latitude">latitude</real>
        <real alias="rtk_longitude">longitude</real>
        <integer>rolled</integer>
      </table>
      <table name="rtk">
        <timestamp>timestamp</timestamp>
        <real>latitude</real>
        <real>longitude</real>
      </table>
    </sqlite>
    <!-- We'll change the generic to write to the new table -->
    <generic delimiter="," id="gps" dbid="diceresults" table="rtk">
        <real index="1">longitude</real>
        <real index="2">latitude</real>
    </generic>
````
So alias is looked for in the rtvals collection, suppose you don't want to store in a gps table... then below will work just fine.
````xml
<table>
    <timestamp>timestamp</timestamp>
    <real alias="lat">latitude</real>
    <real alias="lon">longitude</real>
    <integer>rolled</integer>
</table>

<generic delimiter="," id="gps">
    <real index="1">lon</real>
    <real index="2">lat</real>
</generic>
````

#### So database looks in the rtvals collection, can't generic just give the data instead?
Yes, but only in specific cases (which should be clear because of the examples). 
For this to be possible, the generic must match the table format exactly.

Exactly means:
* the order of the columns nodes and generic nodes must match 
* every column node must be represented in the generic, there are two exceptions handled
  * timestamp columns normally filled by dcafs need to be mentioned with \<filler>timestamp</filler> 
  * epoch columns normally filled by dcafs need to be mentioned with \<filler>epoch</filler> 
  * columns that have a fixed value must be represented by \<filler>the_default_value</filler  
- the generic converts the value to the matching column

A generic that contains 'filler' nodes will always be considered exactly the same. Without such node
the attribute 'exact' must be set to 'yes' (or true or 1).

#### What if the column needs a value that isn't always present?

That is done with the def attribute in the columnode.  
If the corresponding rtval isn't found def will be used instead.
````xml
<table>
    <timestamp>timestamp</timestamp>
    <real alias="lat">latitude</real>
    <real alias="lon">longitude</real>
    <integer def="20">rolled</integer>
</table>
````