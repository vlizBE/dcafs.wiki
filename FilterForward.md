If you want to alter the incoming data of a stream to get a subset of the source (stream etc).

## Creating filters

### In XML

```xml
<!-- An example to filter only the gga out of the stream coming from a RTK GPS -->
<filters>
   <!-- full blown version -->
  <filter id="GGA"> <!-- How it will be referenced, filter:gga -->
    <sources>
      <source>raw:title:RTK</source> <!-- What is the WRITABLE the data comes from, so can be another filter -->
    </sources>
    <rules> <!-- the rule(s) for this filter -->
      <rule type="start">$GPGGA</rule> <!-- the message should start with $GPGGA -->
    </rules>
  </filter>
   <!-- shorter version for single source and single rule -->
   <filter id="GGA" src="raw:title:RTK" type="start">$GPGGA</filter>
</filters>
```

### In telnet

The base command is 'filters' or 'fs'.
The following will result in the same xml as above:

fs:addblank,GGA,raw:title:RTK  
fs:addstep,GGA,start:$GPGGA

or

fs:addblank,GGA  
fs:addsource,GGA,raw:title:RTK  
fs:addstep,GGA,start:$GPGGA

If the filter shouldn't be written to the xml then addtemp should be used instead of addblank.

## Using filters

**As mentioned earlier:**  
fs:addsource,id,source -> add the source to a filter  
fs:addrule,id,type:value -> add the rule to a filter

**Other commands:**  
fs:? -> Returns a list of all the available commands  
fs:list or fs -> Returns a list of all the stored filters  
fs:remove,id -> Remove the filter with the given id  
fs:delrule,id,index -> Remove a rule from a filter based on the index given with fs:list  
fs:rules -> Get a list of all the possible rules with a short explanation  

**Remarks** 
* A filter isn't active if there's no request issued for its data. Meaning the source won't send data to a filter that isn't sending the filtered data to somewhere.
* like all the other commands, a task can create or alter a filter (not that i know a use case)
* The id is case insensitive, stored in lowercase