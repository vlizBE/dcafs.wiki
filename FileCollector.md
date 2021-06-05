# FileCollector

Being a Collector means that it can receive data from a single source and then store it in some form.

This particular collector:
* Writes data received to a file

## Purpose
Store data from a source in a file.

## Main features
* Flushing of data from memory is based on time since data received or amount of messages received
* By default system newline is used, but can be altered
* Multiple header lines allowed that used the set newline

## Example

```xml
  <filecollectors>
    <file id="sensor" src="raw:test"> <!-- the id and the source of data -->
      <flush batchsize="10" period="15s"/> <!-- Write if 10 messages are received or the data is 15s old -->
      <destination>csv/data.csv</destination> <!-- file to write to -->
      <header>columnnames</header> <!-- header line -->
      <header>units</header> <!-- another header line -->
    </file>
  </filecollectors>
```
