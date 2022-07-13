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
      * [6. Summary](Getting-to-know-dcafs#6-summary)
    * [B. Altering the raw data (=forwards)](Getting-to-know-dcafs#6-altering-the-raw-data-forwards)
      * [1. FilterForward](Getting-to-know-dcafs#1-filterforward)
      * [2. MathForward](Getting-to-know-dcafs#2-mathforward)
      * [3. FilterForward](Getting-to-know-dcafs#3-filterforward)
    * [C. Summary of A and B](c-summary)
    * [D. Lets kick it up a notch](Getting-to-know-dcafs#d-lets-kick-it-up-a-notch)
      * [1. Interact with a stream](Getting-to-know-dcafs#1-interact-with-a-stream)
      * [2. Generics and databases revisited](Getting-to-know-dcafs#2-generics-and-databases-revisited)
      * [3. Forwards expanded with paths](https://github.com/vlizBE/dcafs/wiki/Getting-to-know-dcafs#3-forwards-expanded-with-paths)
      * [4. How the generics store the data, rtvals](Getting-to-know-dcafs#4-how-the-generics-store-the-data-rtvals)
    * [E. Beyond the basics](https://github.com/vlizBE/dcafs/wiki/Getting-to-know-dcafs#e-beyond-the-basics)
      * [1. EmailWorker](Getting-to-know-dcafs#1-emailworker)
      * [2. TaskManager](Getting-to-know-dcafs#2-taskmanager)
      * [3. TransServer](Getting-to-know-dcafs#3-transserver)
      * [4. I2CWorker](Getting-to-know-dcafs#4-i2cworker)
      * [5. IssuePool](Getting-to-know-dcafs#5-issuepool)
    * [D. Combined Simulations](Getting-to-know-dcafs#d-combined-simulations)
      * [1. Pump](Getting-to-know-dcafs#1-pump)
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