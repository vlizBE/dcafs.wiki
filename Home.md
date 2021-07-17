## Welcome to the dcafs wiki!

> Note: I'm still building this wiki and it's far from complete (or in final form) as of 24 june 2021. 

* To slowly be introduced to how dcafs works, follow: [Getting to know dcafs](Getting-to-know-dcafs)
* To look up more in depth information on a specific topic, check the links to the right.


## New Functionality

Starting from 0.10.0 i'll list new functionality that has been added here.
### 0.10.3
- Waypoints! If there's a GPS connected to the system, dcafs can check on a preset interval to see if the device has come close or moved away from a position. Based on this action, cmd's can be executed.

```xml
    <waypoints latval="lat_rtval" lonval="lon_rtval" sogval="sog_rtval"><!-- how the lat,lon,sog is stored in rtvals -->
      <waypoint id="wp_id" lat="51.251135" lon="2.15155" range="150">
          <name>dock</name>
          <travel id="leave_harbor" dir="out" bearing="from 100 to 180">
            <cmd>email:admin,Leaving harvor,st</cmd> <!-- Notify the admin that the ship left the harbor -->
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
  - Added attribute stoponfail to tasks, if no/false/0 this will cause the taskset not to fail on task failure

- CommandPool
  - `store:rtval,value` has been improved to support math operations so `store:dp1,dp1+3`or`store:dp1,dp2+3` is now possible. This can be used in tasks...


### 0.10.0

**User**
- TaskManager
  - Task 'waitfor' to have a taskset wait for a check to come back positive x amount of times with a set interval
  - waitfor and while now have their own node
  ```xml
    <waitfor interval="5s" checks="5">value below 10</waitfor>
  ```
  - Task can now use the attribute atstartup to prevent it running at startup (interval tasks mainly)
* Other
  - Triggered commands that send an email, now support having a command as content 

**Developer**
- EmailWork replaced with Email fluid api
- Datagram constructors replaced with fluid api
- Commandable interface added to add commands to the CommandPool without extending it
- QueryWriting interface added to write queries etc to a chosen database
