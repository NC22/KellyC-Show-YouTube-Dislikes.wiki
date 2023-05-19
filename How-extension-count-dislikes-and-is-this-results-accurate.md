Results accuracy depends on providers that extension uses to get data from. You can check data sources order and what source active at current in extension settings. You can enable "Addition options" -> "Display data source in ratio bar popup" to see data source every time.

I already implemented configuration manager (version > 1.1.1.6) to let user deside which data sources he wants to trust and clearly see from what data sources information was loaded. Also information about data source (cache time, data source name) will be displayed in sentiment bar popup if represented by provider.

<img src="https://catface.ru/userfiles/media/udata_1638553359_aryfgiax.png">

Currently supported data providers :

- YouTube metadata parsing (used by default)
- API by Return YouTube Dislikes (https://returnyoutubedislike.com/)
- API by SponsorBlock (Documentation) - Currently available only for developers on github releases. Uses its own data base so there is almost zero data for current time.
- API by CatFace (my server, currently used as cache for metadata)

Some of "dislike" providers services archivate current data from youtube and then will combine it with itself based on actions that user do via them extension. So of cource its possible that some service can replace data and "cheat", so it will possible to just "turn off" one service manualy in this case. Problem that currently not many independed data services exist and still in development from server side to.

# Technical information

For developers and some people who want to know how extension make requests see source code of api providers here : (dummy.js for methods description)

https://github.com/NC22/KellyC-Return-YouTube-Dislikes/tree/main/extension/lib/api

all callbacks related to https://github.com/NC22/KellyC-Return-YouTube-Dislikes/blob/main/extension/lib/kellyShowRate.js

request starts from background service worker, all cookies data excluded by "credentials : omit" mode

https://github.com/NC22/KellyC-Return-YouTube-Dislikes/blob/main/extension/lib/kellyDispetcher.js#L140

![ALL_final4](https://github.com/NC22/KellyC-Show-YouTube-Dislikes/assets/1849073/c619f33b-6e05-4e00-9f0c-457fb78af459)

