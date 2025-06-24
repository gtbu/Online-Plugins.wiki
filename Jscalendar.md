Jscalendar is a older gadget which just adds a date-field to the place where the call :  gpOutput::GetAllGadgets();  is in the template. 

At the moment gpOutput::GetGadget('jscalendar'); and gpOutput::Get('Gadget','jscalendar'); have no effect - code needs rewriting because users may use several other gadgets parallel.

After installation the user with admin-rights can adjust some parameters and modify the css.

The generated code is 
```
<div class="gpArea_jsCalendar GPAREA"><div id="calendar" style="display: block;">
<span id="dayw">Dienstag</span>
<br>
<span id="day">24</span><br>
<span id="month">Juni</span>
</div>
<div id="clock" style="display: block;">12:54:37</div>
</div>
```