
### Getting Started

**Require the API**  
require_once(SCF.php);  

**Create an Object of the API**  
$my_api = new SCF();  

**All the functions need to be between theese two methods**    
$my_api->startHTMLRender();  
//code  
$my_api->stopHTMLRender();