This Addon was written by [Bill Jones](http://www.geneseo.edu/library/bill-jones) and pulled from:  
https://prometheus.atlas-sys.com/display/ILLiadAddons/DOAJ

This Addon illustrates how more than one button can be added to the Addon.  I have broken this Addon down into pieces to highlight different sections, particularly the ribbon containing the buttons.

Settings for the Addon (some local in the .lua file, some in the config.xml file:
```
local settings = {};
settings.autoSearch = GetSetting("AutoSearch");
settings.StartwithISxN = GetSetting("StartwithISxN");
local interfaceMngr = nil;
local DOAJForm = {};
DOAJForm.Form = nil;
DOAJForm.Browser = nil;
DOAJForm.RibbonPage = nil;
local doajmodstring1 = string.gsub(GetFieldValue ("Transaction", "LoanTitle"), " ", "+")
local doajmodstring2 = string.gsub(GetFieldValue ("Transaction", "PhotoArticleTitle"), " ", "+")
```
Initializing the Addon:
```
function Init()

    interfaceMngr = GetInterfaceManager();
			
    -- Create browser
    DOAJForm.Form = interfaceMngr:CreateForm("DOAJ", "Script");
    DOAJForm.Browser = DOAJForm.Form:CreateBrowser("DOAJ", "DOAJ", "DOAJ");
			
    -- Hide the text label
    DOAJForm.Browser.TextVisible = false;
			
    --Suppress Javascript errors
    DOAJForm.Browser.WebBrowser.ScriptErrorsSuppressed = true;
		
    -- Since we didn't create a ribbon explicitly before creating our browser, 
    -- it will have created one using the name we passed the CreateBrowser method.  
    -- We can retrieve that one and add our buttons to it.
```
The code below is still part of the init() piece, but I am separating this out to highlight how to establish multiple buttons in the ribbon of the Addon.
```
    -- The line below houses the buttons in the ribbon
    DOAJForm.RibbonPage = DOAJForm.Form:GetRibbonPage("DOAJ");
    -- Each of the names in quotes after "DOAJForm.RibbonPage:CreateButton(" name the button.
    -- The second to last value in quotes is the name of the function that is called when the button is clicked.
    -- The last value is the name of the ribbon that groups the buttons
    DOAJForm.RibbonPage:CreateButton("Search ISxN", GetClientImage("Search32"), "SearchISxN", "DOAJ");
    DOAJForm.RibbonPage:CreateButton("Search Title", GetClientImage("Search32"), "SearchTitle", "DOAJ");
    DOAJForm.RibbonPage:CreateButton("Phrase Search", GetClientImage("Search32"), "SearchPhrase", "DOAJ");
```
Continuation of the init() function, calling the first function, named SearchISxN(), when the Addon is run.  What this piece is saying is:  
1.  If "autosearch" is set to TRUE in the config.xml file, then  
2.  If "StartwithISxN" is set to TRUE in the config.xml file, then run the function named SearchISxN()  
3.  If "StartwithISxN" is set to FALSE in the config.xml file, then run the function named SearchTitle()  
4.  Otherwise, don't do anything
```	
    DOAJForm.Form:Show();
            
    if settings.autoSearch then
        if settings.StartwithISxN and GetFieldValue("Transaction", "ISSN") ~= "" then
	    SearchISxN();
	else
            SearchTitle();
	end
    end		 		          
end
```
The functions of the Addon are below, called either when:  
1. The Addon is initialized  
2. The buttons are clicked in the ribbon of the Addon
```
function SearchISxN()
    if GetFieldValue("Transaction", "ISSN") ~= "" then
    	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. GetFieldValue("Transaction", "ISSN"));
    else
        interfaceMngr:ShowMessage("ISxN is not available from request form", "Insufficient Information");
    end
end

function SearchPhrase()
    if GetFieldValue("Transaction", "RequestType") == "Loan" then  
	 	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. "\"" .. doajmodstring1 .. "\"");
    else
	   	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. "\"" .. doajmodstring2 .. "\"");
    end
end

function SearchTitle()
    if GetFieldValue("Transaction", "RequestType") == "Loan" then  
	  	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. doajmodstring1);
    else
	   	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. doajmodstring2);
    end
end
```
In entirety, the .lua file for this Addon is:
```
--  This Addon was pulled from https://prometheus.atlas-sys.com/display/ILLiadAddons/DOAJ
--  This Addon illustrates how more than one button can be added to the Addon

local settings = {};
settings.autoSearch = GetSetting("AutoSearch");
settings.StartwithISxN = GetSetting("StartwithISxN");
local interfaceMngr = nil;
local DOAJForm = {};
DOAJForm.Form = nil;
DOAJForm.Browser = nil;
DOAJForm.RibbonPage = nil;
local doajmodstring1 = string.gsub(GetFieldValue ("Transaction", "LoanTitle"), " ", "+")
local doajmodstring2 = string.gsub(GetFieldValue ("Transaction", "PhotoArticleTitle"), " ", "+")



function Init()

    interfaceMngr = GetInterfaceManager();
			
    -- Create browser
    DOAJForm.Form = interfaceMngr:CreateForm("DOAJ", "Script");
    DOAJForm.Browser = DOAJForm.Form:CreateBrowser("DOAJ", "DOAJ", "DOAJ");
			
    -- Hide the text label
    DOAJForm.Browser.TextVisible = false;
			
    --Suppress Javascript errors
    DOAJForm.Browser.WebBrowser.ScriptErrorsSuppressed = true;
		
    -- Since we didn't create a ribbon explicitly before creating our browser, 
    -- it will have created one using the name we passed the CreateBrowser method.  
    -- We can retrieve that one and add our buttons to it.
	
    -- The line below houses the buttons
    DOAJForm.RibbonPage = DOAJForm.Form:GetRibbonPage("DOAJ");
    -- Each of the names in quotes after "DOAJForm.RibbonPage:CreateButton(" name the button.
    -- The second to last value in quotes is the name of the function that is called when the button is clicked.
    DOAJForm.RibbonPage:CreateButton("Search ISxN", GetClientImage("Search32"), "SearchISxN", "DOAJ");
    DOAJForm.RibbonPage:CreateButton("Search Title", GetClientImage("Search32"), "SearchTitle", "DOAJ");
    DOAJForm.RibbonPage:CreateButton("Phrase Search", GetClientImage("Search32"), "SearchPhrase", "DOAJ");
		
    DOAJForm.Form:Show();
            
    if settings.autoSearch then
        if settings.StartwithISxN and GetFieldValue("Transaction", "ISSN") ~= "" then
	    SearchISxN();
	else
            SearchTitle();
	end
    end		 		          
end



function SearchISxN()
    if GetFieldValue("Transaction", "ISSN") ~= "" then
    	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. GetFieldValue("Transaction", "ISSN"));
    else
        interfaceMngr:ShowMessage("ISxN is not available from request form", "Insufficient Information");
    end
end

function SearchPhrase()
    if GetFieldValue("Transaction", "RequestType") == "Loan" then  
	 	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. "\"" .. doajmodstring1 .. "\"");
    else
	   	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. "\"" .. doajmodstring2 .. "\"");
    end
end

function SearchTitle()
    if GetFieldValue("Transaction", "RequestType") == "Loan" then  
	  	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. doajmodstring1);
    else
	   	DOAJForm.Browser:Navigate("http://www.doaj.org/doaj?func=search&template=&uiLanguage=en&query=" .. doajmodstring2);
    end
end
```