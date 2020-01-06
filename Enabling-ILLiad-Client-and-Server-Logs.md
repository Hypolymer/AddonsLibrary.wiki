**ILLiad Client Log (on the Local PC):** 
  
Find the ILLiadClient.log.config file (located in: C:/Program Files (x86)/ILLiad/ILLiadClient.log.config)<br/>
There is a config in that file called "level" on line 4<br/>
This config can be set to: all, warning, error, debug, and info

1. Change Error level to "ALL"
2. Restart the ILLiad Client

Open the log after an error occurs.  The log is located at:  C:/Users/{your username}/Documents/ILLiad/Logs/ILLiadClient.txt

When you're done investigating errors:<br/>
1. Reset Error Level to "INFO"<br/>
2. Restart the ILLiad Client
  

***

  
**System Manager Log (on the Server):**

Your server administrator will need to go to the server at:

illiad/System Manager/ILLiadSystemManager.log  

Find the ILLiadSystemManager.log file (located in:
{server}/illiad/System Manager)<br/>
There is a config in the file called "Error level"<br/>
This config can be set to: all, warning, error, debug, and info

1. Change Error level to "all"  
2. Restart the SystemManager  
3. Wait 30 minutes (or after you hear of a reported error)  
4. Save a copy of the log file from this location:  illiad/Logs/SystemManger.txt
5. Reset Error Level to "info"  
6. Restart the SystemManager  
  
  
***
  
  
**Connection Manager Log (on the Local PC):**

Create the C:\DEBUG folder. It has to be on the C drive. Inside create a DEBUGON file (no extension) and nothing needs to be inside the file. All of the OCLC Soap requests will be logged. Typically you’ll see a lot of out and in files. The errors are going to be with an “err” in the filename. Let this run for an hour.  Once you’ve captured that, rename the DEBUGON file or remove the DEBUG folder.