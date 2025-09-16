_Sitecounter_ is an older and updated plugin, which collects data (configurable), and therefore You need a cookie.popup with a hint for Your visitors.

* The plugin my throw the error that CounterAdmin::$msg is deprecated(-> error first in Php-9). The solution is to add 

````
{  public array $msg = []; 

```` 
to line 7 of CounterAdmin.php.