Being a **forward** means that it can receive data from one or more sources do something with it
and provide the resulting data as a source for multiple targets.

This particular forward:
* Can filter data based on string based checks
* Can send commands

### Purpose

Filter out data from a source in order for the next steps to only receive what they want/need/can process.

### Main features
* Filter based content (starts with, contains, char at)
* Filter baseon the length of the data  
* Filter based on valid NMEA checksum present
* Allow the 'discarded' data to be requested with the filter:!id command

### Example

A GPS (id:gps) sends out the following data:  
$GPZDA,204418.00,16,05,2021,,*6E  
$GPGGA,204418.00,5113.583474,N,00256.13867,E,4,12,0.8,7.75,M,47.15,M,1.0,1283*79  
$GPVTG,,T,,M,0.0,N,0.0,K,D*26  

Suppose we'd like a filter for each of these sentences. There are a couple of options, that might be a trade of between
speed and processing.

#### Option 1: longest
````xml
<filters>
    <filter id="zda" src="raw:gps"><!-- received all zda, gga, vtg -->
        <rule type="nmea">true</rule>
        <rule type="start">zda</rule>
    </filter><!-- Gives zda -->
    <filter id="gga" src="raw:gps"><!-- received all zda, gga, vtg -->
        <rule type="nmea">true</rule>
        <rule type="start">gga</rule>
    </filter><!-- Gives gga -->
    <filter id="vtg" src="raw:gps"><!-- received all zda, gga, vtg -->
        <rule type="nmea">true</rule>
        <rule type="start">vtg</rule>
    </filter><!-- Gives vtg -->
</filters>
````
The amount of checks to do:
* zda,gga,vtg each checks each sentence twice and this for all three sentences in the message

Total checks: 18 per message


#### Option 2: shorter
Given the simplicity we can use `ff:addshort,id,src,rule:value`.  

So first making sure it's valid nmea: `ff:addshort,validnmea,raw:gps,nmea:true`  
Then use that one to get the zda: `ff:addshort,validnmea,filter:validnmea,start:$GPZDA`
Then use it to get the gga: `ff:addshort,validnmea,filter:validnmea,start:$GPGGA`  
Then use it to get the vtg: `ff:addshort,validnmea,filter:validnmea,start:$GPVTG`

````xml
<filters>
    <filter id="validnmea" src="raw:gps"    type="nmea">true</filter><!-- received all zda, gga, vtg gives valid nmea-->
    <filter id="zda" src="filter:validnmea" type="start">$GPZDA</filter><!-- receives valid zda,gga,vtg gives valid zda-->
    <filter id="gga" src="filter:validnmea" type="start">$GPGGA</filter><!-- receives valid zda,gga,vtg gives valid gga -->
    <filter id="vtg" src="filter:validnmea" type="start">$GPVTG</filter><!-- receives valid zda,gga,vtg gives valid vtg -->
</filters>
````
This decreases the amount of checks a bit:  
* validnmea, 1 check per sentence so 3 checks per message
* zda,gga,vtg 1 check per sentence so 3 checks per message per filter so 9 checks per message

Total checks: 12 per message

#### Option 3: shortest 

````xml
<filters>
    <filter id="validnmea" src="raw:gps"    type="nmea">true</filter>    <!-- received all zda, gga, vtg -->
    <filter id="zda" src="filter:validnmea" type="start">$GPZDA</filter> <!-- receives valid zda,gga,vtg gives valid zda-->
    <filter id="gga" src="filter:!zda"      type="start">$GPGGA</filter> <!-- receives valid gga,vtg gives valid gga-->
    <!-- no need to make filter:vtg because this is the same as filter:!gga --> <!-- gives valid vtg -->
</filters>
````
This decreases the amount of checks further:
* validnmea, 1 check per sentence so 3 checks per message
* zda, 1 check per sentence so 3 checks per message 
* gga, 1 check per sentence so 2 checks per message
* !gga, no extra check because already part of gga

Total checks: 8 per message

#### Conclusion
The first option might be the fastest, but that might not be noticeable. If we consider all filters acitve and compare...  
* Option 1: raw:gps sends out 9 sentences per message, for a total of 18 checks but only one extra step for the result
* Option 2: raw:gps sends out 3 sentences per message, for a total of 12 checks but two steps for the result
* Option 3: raw:gps sends out 3 sentences per message, for a total of 8 checks but worst but two steps for the result

Between option 2 and 3, the third one seems the obvious choice but this comes with a risk. If the device ever sends out 
another sentence, this will fail. At the moment this all happens synchronous with data arriving, so it needs
to be processed between sentences arriving in order to not introduce a delay. 


## Creating filters

### In XML

```xml
<!-- An example to filter only the gga out of the stream coming from a RTK GPS -->
<filters>
   <!-- full blown version -->
  <filter id="GGA"> <!-- How it will be referenced, filter:gga -->
    <sources>
      <source>raw:RTK</source> <!-- What is the WRITABLE the data comes from, so can be another filter -->
    </sources>
    <rules> <!-- the rule(s) for this filter -->
      <rule type="start">$GPGGA</rule> <!-- the message should start with $GPGGA -->
    </rules>
  </filter>
   <!-- shorter version for single source and single rule -->
   <filter id="GGA" src="raw:RTK" type="start">$GPGGA</filter>
</filters>
```

### In telnet

The base command is 'filterforward' or 'ff'.
The following will result in the same xml as above:

`ff:addblank,GGA,raw:RTK  `
`ff:addstep,GGA,start:$GPGGA`

or

`ff:addblank,GGA`
`ff:addsource,GGA,raw:title:RTK`  
`ff:addstep,GGA,start:$GPGGA`

If the filter shouldn't be written to the xml then addtemp should be used instead of addblank.

## Using filters

**As mentioned earlier:**  
`ff:addsource,id,source` Add the source to a filter  
`ff:addrule,id,type:value` Add the rule to a filter

**Other commands:**  
`ff:?` Returns a list of all the available commands  
`ff:list` Returns a list of all the stored filters  
`ff:remove,id` Remove the filter with the given id  
`ff:delrule,id,index` Remove a rule from a filter based on the index given with fs:list  
`ff:rules` Get a list of all the possible rules with a short explanation  

**Remarks** 
* A filter isn't active if there's no request issued for its data. Meaning the source won't send data to a filter that isn't sending the filtered data to somewhere.
* Like all the other commands, a task can create or alter a filter (not that i know a use case)
* The id is case insensitive, stored in lowercase