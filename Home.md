Welcome to the imdbGraphQLPHP wiki!

About localization that recently been added.<br>
First of all a big thanks to @paxter for his help to make this possible!<br>
Localization is available for TitleSearch, TitleSearchAdvanced, Title and Person class but is disabled by default.<br>

### Localization is available in this languages:
>     fr-CA (French Canada)
>     fr-FR (French France)
>     de-DE (German Germany)
>     hi-IN (Hindi Indonesia)
>     it-IT (Italian Italy)
>     pt-BR (Portuguese Brazil)
>     es-ES (Spanish Spain)
>     es-MX (Spanish Mexico)

### And for this countries:
>     CA (Canada)
>     FR (France)
>     DE (Germany)
>     IN (Indonesia)
>     IT (Italy)
>     BR (Brazil)
>     ES (Spain)
>     MX (Mexico)

Don't mix those countries and languages as they are matching pairs<br>

At the moment it does not always work as some data is not translated or not available in the chosen language<br>
So far it only seems to affects this methods:
>     titleYearMovietype()  (title and originalTitle only)
>     photo()               (Image is different and has localized text)
>     plotoutline()         (text is translated)
>     recommendation()      (titles only)

### Enable localization
All configuration options are in /src/config.php:<br>
* $useLocalization = false; (set to true to enable localization, false: default US English) 
* $country = "DE"; (set the desired country) All available options are in the phpdoc
* $language = "de-DE"; (set the desired language) All available options are in the phpdoc

### Caching system
* All configuration options are in /src/config.php
* Caching is based on per method, when cache is enabled every method will create a cache file
* @var string $cacheDir = './cache/'; (set a directory with write permission by the web server user)
* @var bool $useCache = false; (set to true to enable caching)
* @var bool $storeCache = false; (set to true enables storing the cached info)
* @var bool $cacheUseZip = false; (set to enable or disable the use of zip compression)
* @var bool $cacheConvertZip = false; (set to true if you have used gzip in the past but now want to use zip)
* @var int $cacheExpire = 604800; (default cache time in seconds) 604800 == 7 days

### Logger
* To enable logger set the config option $debug to true
* Logger checks return of GraphQL API call is correct or not




