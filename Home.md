# Welcome to the AddonsLibrary wiki!

This guide was created to help Interlibrary Loan practitioners to develop ILLiad Client Addons.  This wiki has been divided into code examples to help you understand different types of functions to build enhanced functionality in your Addon.

There are four different [Types of Addons](https://github.com/Hypolymer/AddonsLibrary/wiki/Types-of-Addons).  For this guide, we will be focusing on Client Side Addons.

**Information you should know about Client Side Addons:**
* Installed in the ILLiad\Addons directory
* Run within the Transactions of the Client using a ribbon and buttons
* Error logs appear in C:\Users\username\Documents\ILLiad\Logs\ILLiadClient.txt
* Refreshed using Manage Addons -> Reset Cache

To see a full Addon, please visit the [Sample Addon](https://github.com/Hypolymer/AddonsLibrary/wiki/Sample-Addon) page or visit:

https://github.com/Hypolymer/AddonsLibrary/tree/master/FriendsURL

This has the AddonShell.lua file, and the Config.xml

The "lesson flow" in using this Wiki will be as follows:
* Lua Code Descriptions
* Useful Tools/String Modifier
* Code/Function Examples
* ILLiad Values
* Executing Commands