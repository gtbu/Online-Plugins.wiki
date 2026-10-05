Fullcalendar is a Calendar-Sections-Plugin  of the author J Krausz from 2015. It needs a google Calendar Id  and a google calendar api Key.

* The actual version uses Fullcalendar 2.3.1 with MIT-License. The actual plugin does not function with php8. 

* A quick fix is to replace in FullCalendar.php all function() with public static function() and  in line 264 ['uniqid '] with ['uniqid']

***

***
Step 1: Get Your Free Google Calendar API Key
To generate an API key, you will use the official developer platform provided by Google:
1. Go to the [Google Cloud Console](https://console.cloud.google.com/). Sign in with your standard, free Google/Gmail account.
2. Create a Project: Click the project dropdown menu at the top left of the page and select New Project. Give it a name (e.g., "My Website Calendar") and click Create.
3. Enable the API: In the top search bar, type "Google Calendar API". Click on it when it appears in the results, then click the blue Enable button.
4. Generate the Key:
	• On the left-hand sidebar, navigate to APIs & Services > Credentials.
	• Click the + Create Credentials button at the top and select API key from the dropdown.
	• Your new free API key will pop up on the screen. Copy it and save it.
(Optional but Recommended: Click "Edit API Key" right after creation and under "API restrictions," restrict the key to only call the "Google Calendar API". This prevents others from stealing your key and using it for other Google services).

***

Step 2: Get Your Google Calendar ID
The plugin needs to know which calendar to pull events from.
[1](https://support.webnus.net/en/article/creating-google-calendar-api-key-1migbo2/). Open Google Calendar on your computer.
[2](https://code.tutsplus.com/how-to-create-a-google-calendar-plugin-for-wordpress--cms-32710t). On the left sidebar, find the calendar you want to display. Hover over its name, click the three vertical dots, and select Settings and sharing.
3. Make the calendar public: Scroll down to the Access permissions for events section. Check the box that says Make available to public. (Note: If you do not make it public, your CMS plugin will fail to fetch the events using just an API key)
4. Copy the ID: Scroll further down to the Integrate calendar section. Find the Calendar ID field.
	• If it is your primary calendar, the ID will simply be your email address.
	• If it is a secondary calendar you created, it will look something like abcdefg12345@://google.com. Copy this full string.

***

Step 3: Insert into Your CMS Plugin
Go back to your  CMS dashboard where your plugin settings are located. Paste your API Key and Calendar ID into their respective fields and save changes. Your plugin should now successfully pull and display your events!
