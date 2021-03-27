This manual won't go into the details of explaining what I2C is and how it's used. For that you should check the datasheet of the device you wish to implement.

### Setup 
First an entry is created in the settings.xml inside the settings node, this looks like this.

```xml
<i2c>
	<bus controller="1"> <!-- Number/id of the controller -->
		<device id="ROM" script="AT24C02D" label="AT24" address="0x50"/>
    <!--
      id -> this has two uses
                1) used to identify the device in telnet and TaskManager etc
                2) Will be passed along to the BaseWorker extension
      script -> name of the file and id for the command script
      label -> Same as other sensors as reference to use in the BaseWorker extension (doAT24)
               if none is given script is used
      address -> the 7-bit address of the device on the bus in hexadecimal format
      -->
	</bus>
</i2c>
```

### Commandset
Next a script can be made to interact with the device, below is a subset.

```xml
<commandset script="AT24C02D">
   <!-- Create a command with the id 'readall', reads are stored as 8 bit integers --> 
  <command id="readall" info="Read the content of all the registers">
		<read reg="0x20" return="32"/>
		<read reg="0x40" return="32"/>
		<read reg="0x60" return="32"/>
		<read reg="0x80" return="32"/>
		<read reg="0xA0" return="32"/>
		<read reg="0xC0" return="32"/>
		<read reg="0xE0" return="32"/>
  </command>
   <!-- The bits attribute changes  the default amount of grouped bits for the whole command to 16 -->
   <!-- By default, the first byte is considered the MSB and result unsigned -->
   <command id="readone" bits="16" signed="no" info="Read the content of that 16bit register">
      <read reg="0x22" return="2"/>
   </command>
   <command id="readthree" bits="16" info="Read the content of that 16bit register">
      <read reg="0x22" return="2"/> <!-- read two bytes and combine to single int -->
      <read reg="0x24" msbfirst="false" return="2"/> <!-- read two bytes and combine to single int in reverse order-->
      <read reg="0x27" bits="8" return="1"/> <!-- read a single byte -->
   </command>
  <command id="clear" info="Write 0x00 to all registers">
		<write reg="0x00">0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00</write>
		<wait_ack>15</wait_ack>
		<write reg="0x08">0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00</write>
		<wait_ack>15</wait_ack>
		<write reg="0x10">0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00</write>
  </clear>
</commandset>
```
This needs the filename AT24C02D.xml and be placed in subdirectory 'devices'.  
Currently there are four different instructions

#### Read

There are two ways of using read.
```xml
<!-- In order to do a read starting at a certain register -->
<read reg="0x20" return="32"/> <!-- This first does a write of 0x00 followed be a read of 32 bytes -->
```
This instruction will first send 0x20 and then request 32 bytes in return.
On the I2C bus this would look like this:  
[START]I2C_Address[W][A]->0x20[AS]->[Start]I2C_Address[R][S]->readByte[0][AM]->readByte[1][AM]->...->readByte[31][NAK][STOP]

In which:
* [start] is the start condition from the master
* [W] last bit of the address is set to signify a write operation
* [R] last bit of the address is cleared to signify a read operation
* [stop] is the stop condition from the master
* [AS] is an aknowledge from the slave
* [AM] is an aknowledge from the master
* [NAK] is a 'Not' aknowlegde issued by the master to tell the slave to stop sending

```xml
<read return="32"/> <!-- This first does a read of 32 bytes -->
```
This results in the following I2C operation: [START]I2C_Address[R][A]->readByte[0][A]->readByte[1][A]->...->readByte[31][NAK][STOP]

> Note: 32 bytes is the maximum allowed by the used library in a single instruction.

**Possible attributes**
* reg : the register to read to
* return : the amount of bytes that should be read
* bits : how many bits should be combined to a single int possible: 8,10,12,16,20,24
* signed : if the received int is signed or not (2s complement)
* msbfirst : if the bytes are received MSB>LSB or LSB>MSB


> **Note:** bits,signed,msbfirst are optional and if not given either the default is used (8,unsigned,msbfirst)
> or what has been set up in the command define.


#### Write 

Again there are two ways to the instruction, but this time the result is identical.
```xml
<write reg="0x08">0x01 0x03 0x02</write> <!-- instead of space ',' or ';' or '\t' are also valid delimiters -->
<write>0x08 0x01 0x03 0x02</write>
```
This results in the following I2C operation: [START]I2C_Address[W][A]->0x08[AS]->0x01[AS]->0x03[AS]->0x02[AS][STOP]
Which writes the given 4 bytes.

#### Alter 

This instruction is used to change the content of a byte register based on the current value and a logical operand.
```xml
<alter reg="0x0F" operand="or">0x10</alter> <!-- Read register 0x0F and apply 'OR 0x10' and overwrite it -->
<alter reg="0x0F" operand="and">0x10</alter> <!-- Read register 0x0F and apply 'AND 0x10' and overwrite it -->
<alter reg="0x0F" operand="xor">0x10</alter> <!-- Read register 0x0F and apply 'XOR 0x10' and overwrite it -->
<alter reg="0x0F" operand="not"></alter> <!-- Read register 0x0F, invert the result and overwrite it -->
```

#### Wait_ack 

This instruction is to make execution of the folllowing instructions wait till the device has responded to a address probe with Acknowlegde.

```xml
<!-- This will do up to 15 probe attempts until either an [AS] was received or 15 fails and the command is cancelled -->
<wait_ack>15</wait_ack> 
```
This results in the following I2C operation: [START]I2C_Address [START]I2C_Address [START]I2C_Address ... [START]I2C_Address[AS]

### Using commandsets 

#### Telnet client

To use a command created with the script, type the following ->  i2c:device id,command
or to use the earlier xml as an example -> i2c:ROM,readall

> **Note:** device-id and command are case sensitive, the user doesn't need to referece the label

What the above actually does is:
* Check if there's a device with the id **ROM**
* If so check if the script **AT24C02D** contains a command **readall**
* If so, add the command to the execution queue
* Notify the TransServer that we want to see the output from the device **ROM**
* If data was read, create a datagram for the BaseWorker as raw[] with label **AT24C02D:readall** and title **ROM**
  and a datagram for TransServer that contains the message I2C(**ROM**|**readall**) data as hex string
* BaseWorker looks for a method called doAT24C02D and passes the datagram to it if found

#### Tasks

Given that all commands used in Telnet can be used in TaskManager with the system output, the earlier command can be used in a Task like this:
```xml
<!-- This will run the command 5 seconds after DAS has finished start-up -->
<task output="system" trigger="delay:5s" >i2c:ROM,readall</task>
```
> **Note:** Commands are added to a queue so will be executed in order and one at a time. For now one worker services all controllers this might change in the future to have one worker per controller.
