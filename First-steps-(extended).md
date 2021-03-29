## A. Requirements & useful tools
* Java11 eg. [AdoptOpenJDK](https://adoptopenjdk.net/releases.html) and select OpenJDK11 (or later), the appropriate OS
    * download the JRE if you plan to use the binaries
    * download the JDK when building the binaries or using it as a library
* Get the source/binaries
  * To build the binaries: [clone the repo](https://github.com/vlizBE/dcafs.git)
  * To use as a library: add (todo) as a maven dependency or download the binaries 
  * The use standalone, get the binaries from latest release
* Recommended tools: 
  * a telnet client eg. [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or just telnet in linux
  * a text editor with xml syntax highlighting [Notepad++](https://notepad-plus-plus.org/downloads/)
  * to view/edit SQLite files [DB Browser for SQLite](https://download.sqlitebrowser.org/DB.Browser.for.SQLite-3.12.0-win64.msi) 
  * to test tcp/udp connections [Yat](https://sourceforge.net/projects/y-a-terminal/) 
  * a java IDE [Intellij Idea Community Edition](https://download.jetbrains.com/idea/ideaIC-2020.3.2.exe) or [Visual studio code (VSC)](https://aka.ms/win32-x64-user-stable)

## B. Getting started

#### Starting dcafs
* If you use the binaries it's recommended to java -jar dcafs* to start it in a console window. All the feedback/errors
  should appear in the logs but it's easier than refreshing those.
* The last line in the console should be "Barebone boot finished!" if not using console, you know dcafs has booted if a
  settings.xml file (and other folders) have been generated near the .jar.

>Note: If this doesn't work, chances are Java wasn't installed properly.

#### First steps
* Open the created settings.xml (in the recommended notepad++ or any other xml syntax highlighting editor), the reason for
  this is that you can follow what dcafs generates. Furthermore, not everything is possible through the telnet interface (yet),
  so at some point it will be necessary/quicker to alter that file.
* Open Putty and set up a telnet connection to hostname localhost, port 23 and connection type telnet.  
  Save this as dcafs_local.
* Open two or three dcafs_local sessions (while setting up, it's easier if there are two or more)
    * One session to issue commands
    * Once session to see the relevant help or command overview
    * Once session to see incoming data
* Now you should have the settings.xml and two or more telnet sessions in view and the console somewhere.
* Start with sending the command 'h' or 'help' in one session, then adjust the windows size and send it again...
* Follow the workflow detailed in the help.

### General telnet tips
* Left/right arrow keys don't work... they will at some point but it's not high on the todo list. 
* Up arrow followed by enter will redo the last send command
* Ending any command with !! will store this as the start of any following commands (or when using an empty command), sending !! again cancels this. Eg. the command ss:send,sensorid,!! will send everything to the specifiec sensor so you only need to type it once.
* Most command groups have extra help/listing if you send a ? eg ss:? or dbm:? etc
* cmds gives a full list of all available commands, this can be filtered with cmds:x where the commands show start with x