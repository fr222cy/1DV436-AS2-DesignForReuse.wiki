## All accessible functions  
### startHTMLReader()  
Parameter: None  
Return : String : "DOCTYPE html"  "html"  "body"  
### stopHTMLReader()  
Parameter: None  
Return : String : "/body"  "/html"  
### updateCurrentFolder()  
Parameter: None  
Void() : 
_Checks if three different Posts has happen during the reload_  
1. **$_POST['fileDelete']** If a user has pressed delete on a file/folder.  
   
2. **$_POST['openFile']**  If a user has pressed Open on a folder.  
3. **$_POST['goBack']** If the user has pressed Back in a subfolder.         