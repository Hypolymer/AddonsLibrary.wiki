# Welcome to the AddonsLibrary wiki!

This guide was created to help Interlibrary Loan practitioners to develop ILLiad Client Addons.  This wiki has been divided into code examples to help you understand different types of functions.

There are four different types of Addons.  They are:

Client Side Addon
* Installed in the ILLiad\Addons directory
* Run within the Transactions of the Client using a ribbon and buttons
* Error logs appear in C:\Users\username\Documents\ILLiad\Logs\ILLiadClient.txt
* Refreshed using Manage Addons -> Reset Cache

Main Form Addon
* Installed in the ILLiad\Addons directory
* Run within the main part of the Client (above Borrowing, Document Delivery, and Lending) using a ribbon and buttons
* Error logs appear in C:\Users\username\Documents\ILLiad\Logs\ILLiadClient.txt
* Refreshed by restarting ILLiad

System Addon 
* Installed in the ILLiad\Addons directory
* Run within the Client through Registered Event Handlers
* Error logs appear in C:\Users\username\Documents\ILLiad\Logs\ILLiadClient.txt
* Refreshed by restarting ILLiad

Server Addon
* Installed through Customization manager and saved in a database
* Run outside of the Client on the server at specific time intervals
* Error logs appear in C:\Users\username\Documents\ILLiad\Logs\CustomizationManager.txt
* Refreshed by increasing the version number in the Config window


To see a full Addon, please visit:

https://github.com/Hypolymer/AddonsLibrary/tree/master/FriendsURL

This has the AddonShell.lua file, and the Config.xml

