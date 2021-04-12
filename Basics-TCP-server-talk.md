## Communicating

Now that there's an active connection, data can be exchanged.

**Receiving**  
If we send Hello from Yat nothing would appear to happen on the dcafs side. But when using `st` again.
```
Streams
TCP [yat|void] localhost/127.0.0.1:4000 29s [-1s]
````
So 29 seconds ago 'something' with a valid eol was received.  
Looking in the dcafs folder, there's a folder called raw and in there should be a folder 2021-04 (yyyy-MM) and this should contain a file 2021-04-10_RAW_0 (so current data_raw_index.log).  
Opening this file:
```
[2021-04-10 10:48:25.533]	1	void|yat	Hello
```
So it starts with the time it was received, followed by priority (don't care about that for now), then the label and id of the stream and finally the data.  

Ok, so the data did arrive, but we still didn't get it in the telnet window...  
To do that, type `raw:yat` (or `raw:id:yat` or `raw:label:void`)  
_Response:_Request for raw:yat ok.  
Now anything send from Yat will appear in the telnet window till we send two empty commands (press enter twice).  

`raw:yat` is considered the source for the stream, this will come back later.

**Sending**  
There currently two ways of sending data.   
1. `ss:send,yat,hello` will result in the reply 'Data written' and should appear in Yat.
2. `streams`gives a numbered list containing _S1:yat_, so `S1:hello2?` works just the same  

If you want to actually do more back and forth with the server, you can start with `S1:!!` this tells dcafs 'everything typed from now on should be preceded with S1:. To end this, send `!!`. What if i want to send !! to the device? Then you'll have to use hexadecimal escape ascii `\x21\x21`.  

Furthermore, hex escape and regular ascii can be combined, sending `exclamation\x21?` will be received just like `exclamation!?`.  

## Summary
**Commands**
* Adding a tcp server connection: `ss:addtcp,id,ip:port,label`
* Getting the current status of dcafs: `st` or `status` if the first one is to short
* Receiving the data fromm a connection: `raw:givenid` or `raw:id:givenid` or `raw:label:givenlabel`
* Getting a list of all the available streams: `streams`
* Sending data to a stream: `Si:data` or `ss:send,givenid,data`

**Good to remember**  
* All received data is stored in the raws folder, send data is **not**.
* Ending a command with `!!` will prepend this command to all the following issued commands till just `!!` is send again
* It's possible to send binary data using `\xhh`, this can be mixed with regular data.