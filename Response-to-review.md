**The review was sound. It mentioned some bugs that we couldn't replicate:**
* when refreshing the page, dataset and dates stay the same and variable and point on the map
are removed. And you can't choose a variable after that before you change dataset. 
* sometimes i got "Failed to lookup view "error" in views directory" message in console but i
could not reproduce it consistantly and application still worked.

**It also mentioned errors by HTML and CSS validator which are fixed or removed:**
* Named character reference was not terminated by a semicolon. (Or & should have been
escaped as &amp;.) [Line 86] 
* Bad value false for attribute disabled on element select. [98] 
* Saw a form start tag, but there was already an active form element. Nested forms are not
allowed. Ignoring the tag [Line 124] 
* Attribute visibility not allowed on element div at this point. [Line 135] 
* Attribute visibility not allowed on element input at this point. [Line 168] 
* End tag br. [Line 178]
* input::-webkit-calendar-picker-indicator {opacity: 100;} is redundant and removed [Line 23].

**Review also noticed us that there was a requirement(mentioned below) that does not have issue linked to it nor was it selectable in the application - this requirement is old and somehow we missed to remove it:**
* The user should be able to select station (when the dataset has stations) from where the
weather data is collected. If currently viewed dataset doesn't include stations then there is no
option to choose station. If there are stations available, user can select multiple stations to
combine data into one graphic.   