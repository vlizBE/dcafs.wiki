# Datapaths

## Purpose

To provide an alternative way to order the forwards (and generics) in a way that corresponds more with how the data 
passes through  them.

## Main Features
- Structure the various forwards according to how the data goes through them instead of the type
- Make the definition of the forwards shorter by omitting id and src where possible
- At runtime reload with retention of targets `path:reload,id`

## Drawbacks
- At the moment it's not possible to request the result of a sub forward. But given that they can be reloaded at runtime
while maintaining targets, you could just put the other following steps in comment to see what goes wrong.

## Commands

* `path:addblank,id<,src>` Adds a blank id with the given src to settings.xml
* `path:list` Get a list of all currently existing paths
* `path:reload,id` Reload the path with the given id 

### Example

## Standard usage 

Suggest you get the data from a stream with id 'random': 
This is test 5
Hello World?

For the example we'll:
- alter that 5 to 6 
- replace 'This' to 'That'
  
Before datapaths the xml would look like this.
````xml
<dcafs>
    <filters>
        <filter id="getthis" src="raw:random" type="start">This</filter>
    </filters>
    <editors>
        <edit id="this_to_that" src="filter:getthis" type="replace" find="This">That</edit>
    </editors>
    <maths>
        <math id="incr"  src="edit:thisthat" delimiter=" ">i3=i3+1</math>
    </maths>
</dcafs>
````
To see the result we use `math:incr`.

To achieve the same result with datapaths:
````xml
<!-- If no id is given, this will be generated based on the position in the path, so pathid_stepnr -->
<!-- If no src is given, this will be the output of the previous node or the path src if it's the first one, filters
     are a special case, but this will be shown later -->
<dcafs>
    <datapaths>
        <path id="alter" src="raw:random"> <!-- The src is what the first node gets -->
            <filter type="start">This</filter> <!-- dcafs doesn't find an id so will assume alter_1 nor a src so use the raw:random-->
            <edit type="replace" find="this">That</edit> <!-- again assume id alter_2 but this time use filter:alter_1 as src-->
            <math delimiter=" ">i3=i3+1</math><!-- id will be math:alter_3 and src edit:alter_2 -->
        </path>
    </datapaths>
</dcafs>
````
To see the result we use `path:alter` because this cmd will give the target to the last step.  
So this way, you can omit code that dcafs can safely assume. 

What is also possible is to keep the path in a separate file.
````xml
<!-- in the main settings.xml -->
<dcafs>
    <datapaths>
        <path id="alter" src="raw:random" import="paths/alter.xml"/>
    </datapaths>
</dcafs>
````
Then a separate file alter.xml with the structure.
````xml
<dcafs>
    <path id="alter"> <!-- if there's only one path, then the id can be omitted -->
        <!-- same content -->
    </path>
</dcafs>
````
### Custom src

The above was meant as a drop in replacement for a collection of math,filter,editors that start with data from a src.  
But it's also possible that the path generates the src instead of receiving it.

For example
````xml
<path id="custom">
    <customsrc interval="1s">Hello World</customsrc>
</path>
````
That would give the next step (or whoever requests path:custom) 'Hello World' every second.

What's also possible:
````xml
<path id="custom">
    <customsrc interval="1s">Hello World {double:datapoint}</customsrc>
</path>
````
Difference being that the path will look for a doubleval with the ide datapoint and insert this.

And finally:
````xml
<path id="custom">
    <customsrc type="cmd" interval="1s">st</customsrc>
</path>
````
This will assume the value (in this case 'st') is a command and will output the result from it.
With this example it would be possible to see status result in the telnet window updated every second.

But except for the last one, there's no practical use given...  
Let's assume you have multiple temperature sensors and want to see an overview of these

````xml
<path id="custom">
    <customsrc type="cmd" interval="1s">{utc} T1:{double:temp1}°C T2:{double:temp2}°C T3:{double:temp3}°C</customsrc>
</path>
````
Or a tad more complicated, for this we'll use an optional feature and that's defining the delimiter as an attribute
in the path making it the default delimiter for all the steps (default because you can still override it).

````xml
<path id="custom" delimiter=",">
    <customsrc type="cmd" interval="1s">{utc},{double:temp1},{double:temp2},{double:temp3},1</customsrc>
    <math>i4=(i1+i2+i3)/3</math> <!-- Calculate the average, and put it where the 1 was -->
    <edit type="resplit">i0 T1:i1°C T2:i2°C T3:i2°C Avg:i3°C</edit>
</path>
````

## Optional

### Generics

It's allowed to add relevant generics inside the path node, but these need to have a proper id.  
The generic lookup code will also check the imported files for generics.
> Note: Giving the generic an id isn't mandatory.
````xml
<dcafs>
    <datapaths>
        <path id="alter" src="raw:random"> <!-- The src is what the first node gets -->
            <filter type="start">This</filter> <!-- dcafs doesn't find an id so will assume alter_f1 nor a src so use the raw:random-->
            <edit type="replace" find="this">That</edit> <!-- again assume id alter_e1 but this time use filter:alter_f1 as src-->
            <math delimiter=" ">i3=i3+1</math><!-- id will be math:alter_m1 and src edit:alter_e1 -->
            <generic id="randomstore" delimiter=" ">
                <real index="3">value</real>
            </generic>
        </path>
    </datapaths>
</dcafs>
````

### Multiple paths in a single path...

Because both id and src aren't overwritten if they are already present, if we wanted to do something with the other 
sentence (Hello World), this can be done in the same path.  
Let's replace world with Europe.
````xml
<dcafs>
    <datapaths>
        <path id="alter" src="raw:random"> <!-- The src is what the first node gets -->
            <filter id="this" type="start">This</filter> <!-- we give it the id 'this' for ease of use but could still omit it -->
            <edit type="replace" find="this">That</edit> 
            <math delimiter=" ">i3=i3+1</math>
            
            <edit src="filter:!this" type="replace" find="world">Europe</edit>  <!-- the id will be alter_e2 -->
            <!-- filter:!this means the discarded results from filter:this -->
            <!-- if that first filter wouldn't specify an id, then src="filter:!alter_f1" would work -->
        </path>
    </datapaths>
</dcafs>
````
This also changes the data given from `path:alter` to `edit:alter_e2`!

### Default delimiter

It's possible to set a default delimiter for all steps in the path.  

````xml
<dcafs>
    <datapaths>
        <!-- This earlier example that uses a space a delimiter in two steps -->
        <path id="alter" src="raw:random"> 
            <filter type="start">This</filter> 
            <edit type="replace" find="this">That</edit> 
            <math delimiter=" ">i3=i3+1</math>
            <generic id="randomstore" delimiter=" ">
                <real index="3">value</real>
            </generic>
        </path>
        <!-- Could also be done like this -->
        <path id="alter" src="raw:random" delimiter=" "> 
            <filter type="start">This</filter> 
            <edit type="replace" find="this">That</edit> 
            <math>i3=i3+1</math>
            <generic id="randomstore">
                <real index="3">value</real>
            </generic>
        </path>
    </datapaths>
</dcafs>
````

### Consecutive filters
Given that filters have the option to forward the discarded data instead of the allowed data (filter:!id), it's possible to omit id and src from any filter element that should use the reverse of the previous one.
```xml
<dcafs>
    <datapaths>
        <!-- This earlier example that uses a space a delimiter in two steps -->
        <path id="alter" src="raw:random"> 
            <filter id="thisf" type="start">This</filter> 
            <editor>alter someting</editor>
            <math>calc something</math>
           
            <filter src="filter:!thisf" type="start">That</filter> 
        </path>
        <!-- Could also be done like this -->
        <path id="alter" src="raw:random" delimiter=" "> 
            <filter type="start">This</filter>  <!-- id will be assumed alter_f1 and src="raw:random" -->
            <editor>alter someting</editor>
            <math>calc something</math>
           
            <filter type="start">That</filter> <!-- id will be assumed alter_f2 and src="filter:!alter_f1" instead of "math:alter_m1" -->
        </path>
    </datapaths>
</dcafs>
```


