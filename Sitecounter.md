Sitecounter is an older and updated plugin, which collects dta (adjustable). therefor You need a cookie.popup for You visitors.

The plugin my throw the error that CounterAdmin::$msg is deprecated(-> error first in Php-9). The solution is to add 

````
{  public array $msg = []; 

```` 
to line 7 of CounterAdmin.php.