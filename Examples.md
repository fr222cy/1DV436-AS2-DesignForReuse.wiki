
### 8 Step guide for a simple application using SCF.  

**1. Add a new folder named "collections" in the root (next to your index.php)**

***
   

**2. Start session & Require the API**  
session_start();  
require_once(path../SCF/SCF.php);  

***

**3. Create an Object of the API**  
$my_api = new SCF();  

***

**4. All the functions need to be between these two methods**    
$my_api->startHTMLRender();  
//code  
$my_api->stopHTMLRender();  

***

**5. Add Folder and Search Form**  
$my_api->startHTMLRender();  

$my_api->addFolderForm();  
$my_api->addSearchForm();  
$my_api->updateCurrentFolder();
    
$my_api->stopHTMLRender();  

_A button named "Create Folder" will appear and if it is pressed a new folder will be created in "collections" with
an unique-ID between 0 and 10000, this folder is now accessible._  
_You can now use the search form which will be used to loop through the "collection" folder and find the specific folder._  

_On each post the updateCurrentFolder() function is called, It checks for different POST, such as if something is deleted or not._
***
**6. Now we need to check if a user has searches for a valid folder**  

if($my_api->getSearchInfo()['isMatch'] || isset($_SESSION['searchID'])){  
**if the user is in the specific folder, we create a session of the post (ID="searchID")**   
$my_api->startFolderSession($_POST['searchID]);}  

***

**7. Add the File form**  

$collectionID = $_SESSION['searchID];  
$my_api->addFileForm($collectionID);  
  
_The function addFileForm() requires a collectionID so it knows which collection it should add the file on._

***

**8. Retrieve Content from current folder**  

$array = $my_api->getFolderContent($currentFolderID);

_getFolderContent() returns all files as objects in the current folder, if no content is found it returns 0._ 

if($array != 0){  
foreach($array as $item){    
echo $item->Name();}  
}  
  
 

_Now all the files in the folder will be printed._  

***  
**9.(Optional) Add a back-button**  
  
$my_api->startFolderSession($_POST['searchID']);  
  
**Check if we are in a childfolder**  
if($my_api->isInChildFolder())  
{  
echo $my_api->getBackButton;  
}  

Are you confused? [See Functions](https://github.com/fr222cy/1DV436-AS2-DesignForReuse/wiki/functions)
  
