There are many fields in the ILL request that you will want to get information from for your ILLiad Addon.  
The table the information is pulled from is usually the Transactions Table.  
For more information about fields within the Transactions Table, visit:  
https://prometheus.atlas-sys.com/display/illiad/Key+ILLiad+Data+Tables

To get the value of a field within the table, use the following command:
```
GetFieldValue("Name of Table", "Name of Field");
```
Below are common fields used to get data from.

LoanAuthor (Author for a returnable item)
```
GetFieldValue("Transaction", "LoanAuthor");
```
LoanTitle (Title for a returnable item)
```
GetFieldValue("Transaction", "LoanTitle");
```
ArticleAuthor (Author for an article)
```
GetFieldValue("Transaction", "PhotoArticleAuthor");
```
ArticleTitle (Title for an article)
```
GetFieldValue("Transaction", "PhotoArticleTitle");
```
JournalTitle (Title for a journal)
```
GetFieldValue("Transaction", "PhotoJournalTitle");
```
ISSN (ISSN or ISBN for a request)
```
GetFieldValue("Transaction", "ISSN");
```

A variable can be set to these values, or the values can be concatenated directly into a string.

There are a few fields in the request that you will want to set information via your Addon.  
The database table the information is set in is the Transactions Table.  
You will need to create a variable that stores the value you want to save in the transaction field.  
For more information about fields within the Transactions Table, visit:  
https://prometheus.atlas-sys.com/display/illiad/Key+ILLiad+Data+Tables

To set the value of a field within the table, use the following command:
```
SetFieldValue("Name of Table", "Name of Field", variableValue);
```
Item Call Number
```
SetFieldValue("Transaction", "CallNumber", variableValue);
```
Item Location
```
SetFieldValue("Transaction", "Location", variableValue);
```
Item Number
```
SetFieldValue("Transaction", "ItemNumber", variableValue);
```
ItemInfo1 (This could also be ItemInfo2, ItemInfo3, ItemInfo4, ItemInfo5)
```
SetFieldValue("Transaction", "ItemInfo1", variableValue);
```