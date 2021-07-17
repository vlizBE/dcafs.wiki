## Welcome to the dcafs wiki!

> Note: I'm still building this wiki and it's far from complete (or in final form) as of 24 june 2021. 

* To slowly be introduced to how dcafs works, follow: [Getting to know dcafs](Getting-to-know-dcafs)
* To look up more in depth information on a specific topic, check the links to the right.


## New Functionality

Starting from 0.10.0 i'll list new functionality that has been added here in the current major version and then integrate it in the getting to know etc.

### 0.10.5

Datapaths!
At the moment the standard structure of the forwards in the settings.xml looks like this.
````xml
<dcafs>
    <filters>
        <filter id="filter1" src="raw:data1">filter1</filter>
        <filter id="filter2" src="raw:data1">filter2</filter>
    </filters>
    <editors>
        <editor id="editor1" src="filter:filter1">editor1</editor>
        <editor id="editor2" src="filter:filter2">editor2</editor>
    </editors>
    <maths>
        <math id="math1" src="editor:editor2"></math>
    </maths>
</dcafs>
````
Which is still ok to read, but getting close to being overwhelming...
So to try solving this, datapaths were added that allow the 'path' the data travels to be followed instead of jumping around...?
````xml
<dcafs>
    <datapaths>
        <path id="path1" src="raw:data1">
            <filter>filter1</filter> <!-- This will assume id="path1_f1" and src="raw:data1" -->
            <editor>editor1</editor> <!-- This will assume id="path1_e1" and src="filter:path_f1" -->
            <!-- The cmd path:path1 will be translated to editor:path1_e1 -->
        </path>
        <path id="path2" src="raw:data1">
            <filter>filter2</filter>
            <editor>editor2</editor>
            <math>math1</math>
            <!-- The cmd path:path2 will be translated to math:path2_m1 -->
        </path>
    </datapaths>
</dcafs>
````
Or an alternative way. Filters have the option to request the discarded data instead with the ! prefix.
````xml
<dcafs>
    <datapaths>
        <path id="path1" src="raw:data1">
            <filter id="filter1">filter1</filter> <!-- id given but assume src="raw:data1" -->
            <editor>editor1</editor> <!-- This will assume id="path1_e1" and src="filter:path_f1" -->
            
            <filter src="filter:!filter1">filter2</filter> <!-- id assumed path1_f1 and src was given -->
            <editor>editor2</editor>
            <math>math1</math>
            <!-- The cmd path:path1 will be translated to math:path1_m1 -->
        </path>
    </datapaths>
</dcafs>
````
Generics can be added.
````xml
<dcafs>
    <datapaths>
        <path id="path1" src="raw:data1">
            <filter id="filter1">filter1</filter> <!-- id given but assume src="raw:data1" -->
            <editor>editor1</editor> <!-- This will assume id="path1_e1" and src="filter:path_f1" -->
            <generic id="gen"> <!-- Because a generic is the next step, the label of the previous forward is altered to generic:gen -->
                <real index="0">value</real>
            </generic>
            <!-- The cmd path:path1 will be translated to editor:path1_e1 -->
        </path>
    </datapaths>
</dcafs>
````
### 0.10.4

Up until now, the forwards didn't have access to rtvals or any other data that was not received from the src.
In this release support for this was added to the editor resplit command to enable combining data.

In addition {utc} was added to add the current utc timestamp (with millis) or {utcshort} without millis.
````xml
<editor id="editor_resplit" src="raw:data">
    <edit type="resplit" delimiter=";" leftover="remove">"{utc}";i1;{rtval:pd_iout1};i3;{rttext:pd_error}</edit>
</editor>
````

### 0.10.3

Waypoints!
When a GPS is connected to the device, the lat/lon updates can be used to trigger cmd's depending preset waypoints and
with which bearing they are reached (default 0 to 360°). Sog (speed over ground) is used for estimating time of arrival.
```xml
    <waypoints latval="lat_rtval" lonval="lon_rtval" sogval="sog_rtval"> <!-- the id's of the rtvals that hold lat,lon,sog -->
  <waypoint id="wp_id" lat="1" lon="1" range="50"> <!-- Position and range in meters, which is the distance from which travel is checked -->
    <name>harbor</name> <!-- Optional, more readible name, otherwise id is taken -->
    <travel id="leave_harbor" dir="out" bearing="from 100 to 180"> <!-- dir or direction, out/leave or in/enter -->
      <cmd>email:send,admin,Left the harbor at {localtime},st</cmd> <!-- Email admin to inform about leaving -->
    </travel>
  </waypoint>
</waypoints>
```

- The `store:rtval,value` command was replaced with `update:rtval,value` that only updates existing rtvals and `create:rtval,value` was added to allow for creating the rtval(s) first.

### 0.10.2
- Rtvals can now also contain metadata and execute command based on their value. Other functionality:
  - store the last 100 values
  - keep timestamp of the last data
````xml
    <rtvals>
      <double id="tof_range" unit="mm" keeptime="false" >
        <name>distance</name>
        <group>laser</group>
        <cmd when="above 150">issue:start,overrange</cmd>
        <cmd when="below 100">issue:stop,overrange</cmd>
      </double>
    </rtvals>
````  
### 0.10.1
**User**
- TaskManager
  - Now possible to use {rtval:xxx} or {rttext:xxx} in the value of tasks
````xml
<task output="stream:device" trigger="delay:1s">sending {rtval:setp}</task>
<!-- This will send 'sending ' to the device with the current value of setp appended to it -->
````
  - Added attribute stoponfail to tasks, if no/false/0 this will cause the taskset not to fail on task failure

- CommandPool
  - `update:rtval,value` has been improved to support math operations so `update:dp1,dp1+3`or`update:dp1,dp2+3` is now possible. This can be used in tasks...
````xml
<!-- This taskset is run 4 times, and every time the setp rtval will be increased with 5 -->
<taskset id="store" info="Show usage of store" run="step" repeat="4">
    <task output="stream:device" trigger="delay:1s">out_sp_00 {rtval:setp}</task>  <!-- Send it to the device -->
    <task output="system" >update:setp,setp+5</task>	    <!-- Take a step -->
</taskset>
````

### 0.10.0

**User**
- TaskManager
- There was no way of letting a taskset wait for something, so waitfor was added.
  This will wait indefinitely for the req given as value to be met before going to the next step
````xml
  <waitfor interval="5s" checks="5">rtval below 10</waitfor>
<!-- Check when the waitfor is reached and then every 5 seconds till successive positive results were obtained -->
````
- The default behaviour of tasks (not in a set) is that they are executed on startup if they have a trigger, this can
  now be prevented with the 'atstartup' attribute
````xml
<task id="sendhello" output="stream:device" atstartup="no" trigger="interval:1s">Hello World!</task>
<!-- This will only be run if the sendhello task is called directly -->
````
* Other
  - Triggered commands that send an email, now support having a command as content 

**Developer**
- EmailWork replaced with Email fluid api
- Datagram constructors replaced with fluid api
- Commandable interface added to add commands to the CommandPool without extending it
- QueryWriting interface added to write queries etc to a chosen database
