Welcome to the imdbphp6 wiki!

About localization that recently been added.<br>
First of all a big thanks to @paxter for his help to make this possible!<br>
Localization is available for Title and Person class but is disabled by default.<br>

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
open /src/config.php in your favorite editor.<br>
* At line 71 replace false with true to enable localization
* At line 85 choose the desired country (available options are in the phpdoc). Leave the double quotes as they are.
* At line 99 choose the desired language (available options are in the phpdoc). Leave the double quotes as they are.

That is it, if you search for a movie title(), plotoutline() and recommendations() (titles only) are now in the chosen language


### Caching system

Caching system is been re added and all configuration options are in /src/config.php:<br>

$cacheDir = './cache/'; (set a directory with write permission by the web server user)<br>
$useCache = false; (set to true to enable caching)<br>
$storeCache = false; (set to true enables storing the cached info)<br>
$cacheUseZip = true; (set to enable or disable the use of zip compression)<br>
$cacheConvertZip = false; (set to true if you have used gzip in the past but now want to use zip)<br>
$cacheExpire = 604800; (default cache time in seconds) 604800 == 7 days




