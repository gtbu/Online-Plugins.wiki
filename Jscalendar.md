Jscalendar is a older gadget which just adds a date-field to the place where the call :  gpOutput::GetAllGadgets();  is in the template. 

*You can of course also go into a single page to Sections -> files (save and publish). Then edit the added section and you see a dscrollable doropwon with the jscalendar entry (klick,save and publish). Then the calendar icon is not visible in all pages of a theme.

*** Instead better use : gpOutput::GetGadget('jsCalendar'); or gpOutput::Get('Gadget','jsCalendar');(old) because of other parallel used gadgets.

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
**In the style.css of the addon you can modify the frame and more.**