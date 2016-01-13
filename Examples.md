
### Getting Started
**Add a new folder named "collections" in the root (next to your index.php)**

***
   

**Require the API**  
require_once(SCF.php);  

***

**Create an Object of the API**  
$my_api = new SCF();  

***

**All the functions need to be between these two methods**    
$my_api->startHTMLRender();  
//code  
$my_api->stopHTMLRender();  

***

**Add Folder and Search Form**  
$my_api->startHTMLRender();  

$my_api->addFolderForm();  
$my_api->addSearchForm();  

$my_api->stopHTMLRender();  

__