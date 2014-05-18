# Pi Translation
1. How to install a translation
Each module has a /locale directory : language files have to be installed here 
ex : usr/module/locale/mymodule/locale/en for english

2. How to translate Pi-Engine
Pi Engine uses Gettext library to manage its internationalization.
To manage your translation,you'll need one famous tool : PoEdit
To translate a new language : 
* copy the .po files from already available languages (advise: copy english)
* open with PoEdit one .po file, and select your language
* go to Catalog/Preferences : add team on first tab, go to second tab and adapt path. Click on OK
* Click on update button (update from sourcecode)
* start to translate !


