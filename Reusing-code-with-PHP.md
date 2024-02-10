##########   I still need to test all the code here. There may be minor syntax errors. 2024-02-08 19:52 HST

#Reuse of code with PHP.
If you're a seasoned developer this is nothing new. 
If you're learning PHP or another language, reusing code has many benefits, and certainly the way to go.  
This is useful for more than just the web.  But that's what we'll use for our examples here.

An older way that was once popular, was to include a file with static content, from different page files which are unique.
Our quick example of this method will use default_info.php.  This file is included from each file served by the web server.

```
<?php // Our default info (default_info.php) this will page is called from each page file.
$nav_links = array('Home', => '/', 'About' => '/about.php', 'Wiki'=> '/wiki.php');
$contact_info = array(
    'st_addr' => '123 Third Rock Dr.',
    'city'  => 'Past',
    'state' => 'SU',
    'fax' => '444-454-2232',
    'phone' => '444-454-2231'
);

$header='
<!DOCTYPE html>
<html><head>
<title>'.$page_title.'</title>
<script type="text/javascript" src="/scripts/my-javascrpt.js"> </script>
<STYLE type="text/css">

table.locale{background-color: #303030;   border: solid 2px #000000;   filter: alpha(opacity=95);  -moz-opacity: 0.65;  opacity: 0.65;}
table.equip{background-color: #404040;   border: solid 1px #242424;   filter: alpha(opacity=95);  -moz-opacity: 0.75;  opacity: 0.75; }
</style> 
</head><body>
';
$nav_links = array('Home', => '/', 'About' => '/about.php', 'Wiki'=> '/wiki.php');
$footer = "<div class="my-common-footer" ><table width='100%'><tr>"
foreach($nav_links as $k => $v){
    $footer.="<td><a href='$v'>$k</a></td>";
}
$footer.='</tr></table></div>';
?>
```
```
<?PHP ###>  This index page would call the default_info.php file
$page_title='Home';  // defining this prior to including default so the $page_title variable is defined and part of the header content.
include ('default_info.php');
echo $header;
?>
Hello World! <br>
Other html<br>
<?=$footer?>
</body></html>
```
That's not a bad way to go. I still use it often in shorter scripts to include a list of functions. But even better, and more common in the web, is to process everything from the same page. When you're relying on PHP code to do the work, you may be leveraging GET and POST variables.
###>  Passing variables in clear text, especially in the URL, is not a good idea.  But to demonstrate this activity clearly we will for the first example.

```
<?php  
###>  (index.php) this page is the only page directly served to a browser.
###>   It processes all requests displaying different information based on information passed to it. 
###>  It will Contain or include formatting, static information, access management, etc. 
###>  This is often a good way to provide different content to different browser types
###>  

if(isset($_GET['page'])){
	$page=$_GET['page'].'.php';
}else{
	$page='index.php';
}
include($page);  // this page contains the unique information
echo $content;
?>
```
When someone access your site "http://mydomain.org/?page=about", they're loading the index.php with the about.php content.
There are several ways to make this more secure.  One, use an array of values to manage pages, rather than the page name. 
$page_array=array('3j40021' => 'about.php');  The page=3j40021, wouldn't be clear to anyone reading it, and they would never see the name of about.php.

Another way, would be leveraging encoding/decoding and the use reversible encryption to protect the information passed in the URI. Crypt and decrypt gets a little involved with cert generation, so I'll try to cover it in the future.

But you cat even avoid exposing the variable ?page=value&v3=value3 and identify GET vars.  

PHP identifies information after ? as the QUERY_STRING, $_SERVER['QUERY_STRING'].
Here is an example using the query string.

```
$vars_to_pass= array('page'=>'process_request_form.php','email' => "$email", 'Name' => "$name");
$v=implode('<:>',$vars_to_pass);
$v_ser=serialize($v);
$v_64=base64_encode($v_ser);
```

Then reverse the process when the page receives the request.

```
$d=unserialize(base64_decode($_SERVER['QUERY_STRING']));
$vars_array_received=explode('<:>'.$d);
```
Your code can now use the array of variables to assemble content for the page to be displayed.







