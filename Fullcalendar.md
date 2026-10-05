Fullcalendar is a Calendar-Sections-Plugin  of the author J Krausz from 2015. It needs a google Calendar Id  and a google calendar api Key.

* The actual version uses Fullcalendar 2.3.1 with MIT-License. The actual plugin does not function with php8. 

* A quick fix is to replace in FullCalendar.php all function() with public static function() and  in line 264 ['uniqid '] with ['uniqid']