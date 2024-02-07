Welcome to the imdbphp6 wiki!

About localization that i recently added.<br>
First of all a big thanks to @paxter for his help to make this possible!<br>
Localization is available for Title and Person (Not sure which methods are affected) class but is disabled by default.<br>

### Localization is available in this languages:
* fr-CA (French Canada)
* fr-FR (French France)
* de-DE (German Germany)
* hi-IN (Hindi Indonesia)
* it-IT (Italian Italy)
* pt-BR (Portuguese Brazil)
* es-ES (Spanish Spain)
* es-MX (Spanish Mexico)

### And for this countries:
* CA (Canada)
* FR (France)
* DE (Germany)
* IN (Indonesia)
* IT (Italy)
* BR (Brazil)
* ES (Spain)
* MX (Mexico)

Don't mix those countries and languages as they belong together.<br>

At the moment it does not always work as some data is not translated or not available in the chosen language, but that might change if IMDb adds it.<br>
So far it only seems to work for this methods:
*  title()
*  plotoutline()
*  recommendation()  (titles only)

### To enable localization
open /src/GraphQL.php in your favorite editor.<br>
* At line 25 replace false with true to enable localization
* At line 39 choose the desired country (available options are in the phpdoc). Leave the double quotes as they are.
* At line 53 choose the desired language (available options are in the phpdoc). Leave the double quotes as they are.

That is it, if you search for a movie title(), plotoutline() and recommendations() (titles only) are now in the chosen language


