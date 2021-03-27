# Introduction
The end goal is to have the data logged on a database running in the pi and showing it all in Grafana.

## Dcafs features used
* I2C connection
* MathForward
* TaskManager script

## Used hardware
* The [BME280](https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280/) measures barometric pressure, humidity and ambiant temperature. 
* This is connected to a [Neo Pi Air](http://nanopi.io/nanopi-neo-air.html) but any other SBC will do. 

I won't go into detail on the hardware connections etc because this is primarily meant as a guide to dcafs. But make sure you remember the I2C bus used.

## Used software
* dcafs 0.8.2 or newer
* InfluxDB (i followed [this guide](https://pimylifeup.com/raspberry-pi-influxdb/) but pick bmedata as database name)
* Grafana (i followed [this guide](https://grafana.com/tutorials/install-grafana-on-raspberry-pi/))
* [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) (or ssh/telnet command in linux) 

# Initial setup

What I usually do is create a folder named 'scripts' and one called 'java' in the home folder.
* scripts: hold the bash script that starts dcafs on boot and will be executed by crontab
* java: contains the (various) project(s) using dcafs and sometimes the JDK/jre

1. Copy the latest dcafs release to the java folder (and extract it)
2. Run the jar using 'sudo java -jar dcafs-0.*' a lot of text should start appearing  (sudo is needed to host the telnet server) and finally 
DAS.main        Barebone boot finished!
3. Log into the telnet session using putty or telnet command.

# Setting up dcafs

## Connecting to the BME280
0. You can get an overview of all the i2c related commands with i2c:?
1. First we need to be sure that the device is detected on the bus, the device is connected to bus 0.
>i2c:detect,0 
0x76
2. Given that we know nothing else is connected to this bus and the address matches the datasheets options, next up is registering it.
The command for that is i2c:adddevice,id,bus,address,script in our case:
 * id = bme  -> this will be used later to refer to it
 * bus = 0 -> because that's the bus it's on
 * address = 0x76 -> this is the number found with the previous command
 * script = bme280 -> this is the name for the script that will hold all the communication with the chip (and will be created in the scripts subfolder)
>i2c:adddevice,bme,0,0x76,bme280
_Device added, created blank script at devices/bggt.xml_
To check if this worked 
>i2c:list
````
bme -> @0:0x76  using script bme280 with label bme280

-Stored Scripts-
bme280
        cmdname -> what this does (8bits)
````
After this, your settings.xml should look like this:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<das>
  <settings>
    <mode>normal</mode>
    <!-- Settings related to the telnet server -->
    <telnet port="23" title="DAS">
      <ignore/>
    </telnet>
    <i2c>
      <bus controller="0">
        <device address="0x76" id="bme" script="bme280"/>
      </bus>
    </i2c>
  </settings>
  <streams>
    <!-- Defining the various streams that need to be read -->
  </streams>
</das>
```
And a file called bme280.xml will be generated in the devices subfolder with the following content
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<commandset script="bme281">
  <!-- An empty command to start with -->
  <command id="cmdname" info="what this does"/>
</commandset>
```
## Interacting with the BME280

1. Normally this step involves reading the datasheet and figuring the communication out, but we'll skip it. The full bme280 script will be given at the end, but let's limit to temperature now.

Alter the bme280.xml to look like this
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<commandset script="bme280">
<!-- Read the temperature data -->
	<command id="calc_temp" info="Read the temperature registers."  bits="16">
		<read reg="0xFA" bits="20" return="3"/>
		<read reg="0x88" msbfirst="false" return="2"/> <!-- T1: unsigned 16bit -->
		<read reg="0x8A" msbfirst="false" signed="true" return="4"/> <!-- T2 to T3: signed 16bit -->
	</command>
</commandset>
```
The above adds the following info.
* command attribute bits="16" -> All read operations in this command will return 16bits numbers by default
* read node -> execute a read operation on the device
  * reg="0xFA" -> the register to read
  * msbfirst="false" -> the first byte read is the lsb 
  * bits="20"  -> the amount of bits expected in the answer because it doesn't match the default
  * signed="true" -> whether or not the received data is signed 
  * return "3" -> the amount of *bytes* that ought to be received
> Note: Any attribute in the command node counts for all read nodes, unless overriden by read node, so you could add signed="true"  to the command node and remove all occurences of this in the read nodes. But this depends on personal preference.

2. Reload the script to apply it
> i2c:reload
_All files (1) read ok.

3. Before we can see the result of the command, we must request the data from the device to be shown in telnet
> i2c:forward,bme  
_Added forward_
4. Run the command  
>i2c:bme,calc_temp 
_Command added to the queue._  
And a little bit later...  
_bme;calc_temp;518800;28350;26864;50_  

So now dcafs can interact with the sensor but we'd want a continuous stream of data...

## Creating the TaskManager

1. Create a blank manager using
> tm:addblank,scheduler
_Tasks script created, use tm:reload,scheduler to run it._

2. This part hasn't got a telnet interface yet, so we'll have to edit the file directly. So look in the scripts subfolder for scheduler.xml and open it.
3. You'll see that i contains a lot of info for a first time use and some examples, either read it or just delete all comments and the taskset node.
4. Alter the task
<task output="system" trigger="delay:1s">taskset:example</task>
to
<task output="system" trigger="interval:5s">i2c:bme,calc_temp</task>
5. Back in telnet, use the earlier suggested command
> tm:reload,scheduler
_Tasks:reloaded_
6. If nothing else happens, then the forward isn't active anymore. To reactive
> i2c:forward,bme

That's it, now every 5seconds the chip is interrogated for the humidity info. Next step is converting this to actual temperature.

## Creating the MathForward
1. In telnet, create a blank math, command for this is mf:addblank,id,source so...
> mf:addblank,bmet,i2c:forward,bme
_Blank math with id bmet created._
And indeed in the settings.xml and empty node was made, below is the already filled in one
```xml
<maths>
    <math id="bmet" label="generic:bmet" src="i2c:forward,bme">
      <operations>
        <op giveto="maths:scratchpad,*,$" index="2">( (i2/16384-i3/1024)*i4 + ((i2/131072-i3/8192)*(i2/131072-i3/8192))*i5)</op>
        <op index="2">i2/5120</op>
        <op index="2" type="scale">2</op>
      </operations>
    </math>
</maths>
```
2. Reload the math
> mf:reload,bmet
_Math reloaded_
3. Now to see the result in telnet
> math:bmet
_Request for math:bmet ok._

4. Now every 5 seconds the following will be shown, the first line is the raw and the second one has the result of the math
_bme;calc_temp;518416;28350;26864;50_
_bme;calc_temp;20.76;28350;26864;50_

## Storing the data in a database

1. Create a connection to the earlier set up influx db
> dbm:addinflux,influx,bmedata,localhost,user:pass
2. Generate a generic that will feed the data to the database. Given that the format of data is temperature at index 2.
> gens:addblank,bmet,ssr   (ssr=skip0,skip1,real on 2)
Look in the settings.xml for the generics node and alter accordingly
```xml
  <generics>
    <generic delimiter=";" id="bmet" influx="influx">
      <real index="2">temperature</real>
    </generic>
  </generics>
````
3. Reload the generic
> gens:reload

That's it....