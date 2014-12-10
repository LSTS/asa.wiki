#### Import Github Project

In the Welcome screen choose:
`Check out project from version control` and choose `Github`
<br>
When asked: `Would you like to create an Android Studio project for the sources...` say `yes` and keep pressing `next/ok/overwrite/finish` make sure the paths are all correct

***

#### Import Google Play Services
Go to `File->Project Structure` on `Project language level` choose `7.0`;
<br>
Still on `Project Structure` go to `Modules` click the `green plus sign on top`, choose `Import Module`, navigate to the Google Play services lib in: `YourAndroidSDKlocation/sdk/extras/google/google_play_services/libproject/google-play-services_lib/`
<br>
When asked: `Would you like to create an Android Studio project for the sources...` say `yes` and keep pressing `next/ok/overwrite/finish` make sure the paths are all correct
<br>
Still on `Project Structure` go to `Modules->Dependencies` click ond the `green plus sign on the right side` and choose `Module Dependency` then `Library` choose `google-play-services` in both.
<br>
Press `apply` and `ok` and restart Android studio