## Accessible functions  
### startHTMLReader()  
**Parameter: None  
Void() : echo : "DOCTYPE html"  "html"  "body"**  
### stopHTMLReader()  
**Parameter: None  
Void() : echo : "/body"  "/html"**  
### updateCurrentFolder()  
**Parameter: None  
Void() :**       
   
_Checks if three different Posts has happen during the reload_  
1. **$_POST['fileDelete']** If a user has pressed delete on a file/folder.  
_The file which has been pressed will be deleted._  
2. **$_POST['openFile']**  If a user has pressed Open on a folder.  
_The path will change to the folder which has been pressed._    
3. **$_POST['goBack']** If the user has pressed Back in a subfolder.  
_The path will change to the previous folder._  
### startFolderSession($_POST['searchID'])  
**Parameter : String : $_POST['searchID']  
Void() :**    
_Starts a new session with the searchID as value._  
### getSearchInfo()  
**Parameter : None  
Return : Array[] : ['isMatch' -> boolean,'searchID' -> searchID]**  
_Gets an array containing a boolean and a searchID, Good too use the first time when there is no Session searchID._  
### addFolderForm()  
**Parameter : None  
Void() : echo : "form action= "$SCF->addFolder()" method = "post" "  
"input type="input" value="Create Folder" name="createFolder" id="createFolder" "**  
  
_Render a form which calls the unaccessible method "addfolder()", which generates a random number between 0-10000
and saves it in the "collections" folder, if the user is in a created folder, the folder will be created in that folder._  
### addSearchForm()
**Parameter : None  
Void() : echo : "form action= "$SCF->searchCollection()" method = "post"   
"input type="input" placeholder="Search Collection By ID" name="searchID" id="searchID"    
"input type="submit" value="Search Collection" name="searchCollection" id="searchCollection" "**  
  
_Render a form which calls the unaccessible method "searchCollection()", which search through all the folders with the current $_POST data and sets the $_SESSION['searchID'] if returns true, returns "Folder not found" if false._  
### addFileForm($collectionID)  
**Parameter : String : $collectionID  
Void() : echo :  
 "form action= "$SCF->addFile($collectionID)" method = "post"  
"input type="file" name="fileToUpload" id="fileToUpload"  
"input type="submit" value="Upload" name="fileToUpload" "**  
  
_Render a form which calls the unaccessible method "addFile()", which requires an CollectionID.  
If the user has choose a file and pressed submit, the file will be uploaded to the collection that has the specific CollectionID._  

### getFolderContent($collectionID)  
**Parameter : String : $collectionID  
Return : Array : Array[$itemObject]**  
_Returns an array of all files in the folder which matched the collectionID._  
1.**$itemObject->Name()** Gets the Name of the file.  
2.**$itemObject->CollectionID()** Gets the CollectionID the file belongs to.  
3.**$itemObject->FolderPosition()** Gets the index of the file in the folder.  
4.**$itemObject->GetActionButton()** Gets a form with a DownloadButton linked to the file if it is a file, else it is a folder and it gets a form with a OpenButton.  
5.**$itemObject->getDeleteButton()** Gets a form that deletes the file/folder if it is pressed.
###isInChildFolder()  
**Parameter : None  
Returns : boolean** 

_Returns true if the user is in a Childfolder (ex. Collections/3534/amj35423jfk), else return false._  

### getBackButton()  
**Parameter : None  
Void() : echo :  
"form method="post"  
"input type="submit" value "<-" name="goBack" id="goBack"**  

_Renders a backbutton that enables the user to step back into previous folders._
