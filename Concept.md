#### This project has 3 main purposes:
<p>
* Provide a Pre-Flight Checklist of requirements with readiness for UAV Takeoff.
<br>
* Assist UAV Takeoff and Landing providing Audio CallOuts to Pilot.
<br>
* Provide a visual HUD and various information of UAV State in Auto Mode.
<br>
</p>

### Architecture
4 [Activities](http://developer.android.com/guide/components/activities.html):
 Settings; CheckList; Manual Mode; Auto Mode
<br>
Within these [Activities](http://developer.android.com/guide/components/activities.html), various [Fragments](http://developer.android.com/guide/components/fragments.html) for different UI components, to name a few:
<br>
Camera feed, audio volume, PFD, Map, Notifications.
<br>
Preferences of user should be persistent between usage and customizable.
<br>
To better portability an external 
[csv](http://en.wikipedia.org/wiki/Comma-separated_values)
file associated with a profile can be saved and loaded anytime.

##### Code Concepts
Following the
[KISS Principle](http://en.wikipedia.org/wiki/KISS_principle), 
the code is written with these concepts in mind:
<br>
* The fewer the abbreviations the better.
* Method's and argument's names should be descriptive making comments dispensable.
* Methods should be short and serve a single simple purpose.
* Partition methods whenever possible.
* Local variables are preferable to global fields.
* Fields should be private and have a getter and setter only if necessary.
* Classes should have few purposes and methods.
* Indentation should be handled by IDE (Eclipse).