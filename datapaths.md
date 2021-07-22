# Datapaths

## Purpose

To provide an alternative way to order the forwards (and generics) in a way that corresponds more with how the data 
passes through  them.

## Main Features
- Structure the various forwards according to how the data goes through them instead of the type
- Make the definition of the forwards shorter by omitting id and src where possible

## Drawbacks
- For now the content of the path can't be altered at runtime

## Example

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
        <edit id="thisthat" src="filter:getthis" type="replace" find="This">That</edit>
    </editors>
    <maths>
        <math id="incr"  src="edit:thisthat" delimiter=" ">i3=i3+1</math>
    </maths>
</dcafs>
````
To see the result we use `math:incr`.

To achieve the same result with datapaths:
````xml
<!-- If no id is given, this will be generated based on the path id followed by the first letter of the node and numeric order 
     So for example a filter node will get pathid_f1 and the next one pathid_f2 etc -->
<!-- If no src is given, this will be the output of the previous node or the path src if it's the first one -->

<dcafs>
    <datapaths>
        <path id="alter" src="raw:random"> <!-- The src is what the first node gets -->
            <filter type="start">This</filter> <!-- dcafs doesn't find an id so will assume alter_f1 nor a src so use the raw:random-->
            <edit type="replace" find="this">That</edit> <!-- again assume id alter_e1 but this time use filter:alter_f1 as src-->
            <math delimiter=" ">i3=i3+1</math><!-- id will be math:alter_m1 and src edit:alter_e1 -->
        </path>
    </datapaths>
</dcafs>
````
To see the result we use `path:alter` because this cmd will be translated to `math:alter_m1`.  
So this omits code that dcafs can safely assume. 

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
Given that filters have the option to forward the discarded data instead of the allowed data (filter:!id), it's possible to omit id and src from any filter element that should use the reverse of the previous one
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


