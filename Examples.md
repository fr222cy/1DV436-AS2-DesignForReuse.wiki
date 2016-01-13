
### Getting Started

**Require the API**  
require_once(SCF.php);  

**Create an Object of the API**  
$my_api = new SCF();  

**All the functions need to be between these two methods**    
$my_api->startHTMLRender();  
//code  
$my_api->stopHTMLRender();