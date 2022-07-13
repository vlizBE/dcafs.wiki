### Introduction
  * [Getting to know dcafs](Getting-to-know-dcafs)
    * [Introduction](Getting-to-know-dcafs#Introduction)
    * [Setup&Startup](Getting-to-know-dcafs#setup--startup)
    * [A. Lets take it slow](Getting-to-know-dcafs#a-lets-take-it-slow)
      * [1. Connect to datasource](Getting-to-know-dcafs#1-connect-to-a-datasource)
      * [2. Look at the received data](Getting-to-know-dcafs#2-look-at-the-received-data)
      * [3. Store the value in memory](Getting-to-know-dcafs#3-store-the-last-value-in-memory)
      * [4. Store the last value in a database](Getting-to-know-dcafs#4-store-the-last-value-in-a-database)
      * [5. What if...](Getting-to-know-dcafs#5-what-if) 
      * [6. Summary](Getting-to-know-dcafs#5a-summary)

### Collect
  * [StreamManager](streampool)
  * [EmailWorker](emailworker)
  * [I2C](i2cworker)
  * [MQTT](mqtt)

### Alter & Forward
  * [Filterforward](filterforward)
  * [MathForward](mathforward)
  * [EditForward](editforward) (todo)
  * Combining
     * [PathForward](datapaths)

### Store
  * [Generic](generics)
  * [ValMap](valmaps) (todo)
  * [DatabaseManager](databasemanager)
  * [FileCollector](filecollector)
  * [LogCollector](logcollector)

### Base components
   * [TaskManager](taskmanager)
   * LabelWorker
     * [Labels](labels)
   * CommandPool
     * [Cmds](cmds)
   * DebugWorker
   * Realtimevalues
   * IssuePool 

### Other
 * [Triggers](triggers)
 * [Good to know?](Good-to-know)
 * [I2C logging to InfluxDB](Logging-environmental-data-using-a-I2C-sensor-on-a-SBC)