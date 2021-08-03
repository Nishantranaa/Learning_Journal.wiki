During week 7 

During this week I watched the recorded zoom meeting with one of Linfox's freelancers who will be our client for our second assignment. The following points are what I have derived from this video. 

> * To develop a website that demonstrates services such as SAP (Software Application Platform).
  
> * He had developed a booking system/yard management system for Linfox. Trucks going out and coming in are tracked by the time scheduled when one comes in and the other goes out. Similar to Translink bus tracking system. Inbound and outbound movement of the warehouse. 

> * Our client requires a dynamic website where he can post the services he can offer such as developing systems like yard management software. The service he offers is application development. Web portal, android application and web application, SAP configuration services. 

> * This must appear to the visitor as a small IT firm that provides IT services. A client can have requirements and we can take it up and deliver the needs to whatever their business requires. 

Links- Understanding SAP https://www.guru99.com/what-is-sap-definition-of-sap-erp-software.html
SAP too is a name to a company this read provides a brief on what they do - technofunc.com/index.php/erp/145-how-sap-works

During this week we had Jian Han come over and gave us a presentation on PHP. Jian is a backend developer at 
myaffiliates. 

Link - https://www.myaffiliates.com/

I was present online and had taken notes on the fundamentals of using PHP. To improve my learning of PHP I downloaded and installed PHP storm. Jian presentation helped me gain a solid foundation in PHP. 

PHP is a hypertext preprocessor. Which takes input in HTML and outputs via HTML markup. 
Scripting vs Compiler. A scripting language processes source code on the fly and is much quicker to work with. Examples of scripting languages are Javascript, Python, PHP and Ruby. A compiler uses source code then compiles it into binary/machine language which is then executed. This executed application does run faster but any update to the code would need to be compiled which does take time. An example is Java.

PHP interprets on the server-side. 

Dynamic means we use programming to create HTML content. 


Link - php.net

Strongly typed vs Loosely typed - Java is strongly typed once a variable is created it cannot be changed to another data type. This makes it more robust and predictable. A scripting language is loosely typed and can change an int data type to a string by assigning it. eg. int $two = 2;
int $two = "2"; the $two now becomes a string. 

Global keyword - If a variable is defined in a global scope and is then accessed by a function without defining it as global then it will not reach it. In the function that variable must be defined as global $a;

Example: 
<?PHP
$a = 1;


function echoGlobalA(){
global $a; // pass it in as a parameter. 
echo $a;
}

echoGlobalA();

?>
 
vardump($variable_name) - useful for debugging to see what's in the object. What is currently in and what is being assigned to. 

& (ampersand) is an alias as it points to the same reference. This is good to conserve memory. 

GET requests in PHP should never be used when dealing with sensitive data. Good for viewing resources like a webpage.
POST is used to manipulate data when you submitting data via an HTML form. When you create new records, can process large amounts of data like uploads. 

HTTP is stateless and it does not remember who you are whilst unless you fire a new request. 
A session remembers all details in that state.
