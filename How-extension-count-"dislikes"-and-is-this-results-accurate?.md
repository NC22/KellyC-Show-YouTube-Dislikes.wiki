Results accuracy depends on providers that extension uses to get data from. You can check data sources order and what source active at current in extension settings. You can enable "Addition options" -> "Display data source in ratio bar popup" to see data source every time.

I already implemented configuration manager in current dev build (version > 1.1.1.6) to let user in future deside which data sources he wants to trust and clearly see from what data sources information was loaded. Also information about data source (cache time, data source name) will be displayed in sentiment bar popup.

<img src="https://catface.ru/userfiles/media/udata_1638553359_aryfgiax.png">

Currently some of "dislike" providers services archivate current data from youtube and then will combine it with itself based on actions that user do via them extension. So of cource its possible that some service can replace data and "cheat", so it will possible to just "turn off" one service manualy in this case. Problem that currently not many independed data services exist and still in development from server side to (Sponsors Block api still in dev - no data, returnyoutubedislikes.com - currently only archivates data, but very accurrate)

But current version any way uses in priority only youtube metrica information from page thats 99-100% accurate, this way of restore data is still available (youtube hides dislikes counter but not "average rating" variable, that lets you calculate dislikes back very accurate). If you want to investigate how - you can read code here https://github.com/NC22/KellyC-Return-YouTube-Dislikes/blob/main/lib/kellyShowRate.js#L296

For now it is most accurate way to get dislikes for now (all athers use cache 1-3 days, so you get actual information with a bit delay).​ 