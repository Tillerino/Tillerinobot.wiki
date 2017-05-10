Tillerinobot is an IRC frontend to get beatmap recommendations based on a player's top10 plays. It runs on osu!'s own IRC server and can be queried from within the osu! client.

![Querying the bot](http://i.imgur.com/v5P0cI9.png)

It accepts the following commands:

* `!help`: display a link to this page.
* `!faq`: display a link to the [[FAQ]] page.
* `!recommend`: gets a recommendation (as in the picture above). There are plenty of options available, see [[Recommendations]].
* `!reset`: "forgets" the given recommendations so far. Only use this if the bot runs out of recommendations. The bot won't respond to this command!
* `!complain`: The last recommendation will be logged as a bad one. This information may used to improve future recommendations. You can give a reason if you want to by typing `!complain some reason`.
* `/np`: displays (if available) information about the beatmap that you're listening to (as in the picture below). If you're playing the map or watching someone playing the map, the selected mods will be taken into consideration if possible. ![Getting specific map information](http://i.imgur.com/voR4g3X.png)
* `!with [mods]`: displays information about the last beatmap (either from a recommendation or /np) with the given mods. Mods need to be given as two character aliases as displayed in score lists. They can be combined by simple concatenation. Examples: `!with DT`, `!with HDHR`, or examples above.
* `!acc [accuracy]`: repeats the last song info with with given accuracy. You can also specify max combo and misses. Example: `!acc 93.5`, `!acc 97.5 821x 1m` ![Querying pp for specific accuracy](http://i.imgur.com/FxjrioR.png)
* There are a few [[Settings]] commands.
* `!u`: gives you detailed information about your last plays and the pp you gained from them. Data provided by [Ameo](http://ameobea.me/osutrack/). For more information, see [[osu!track]].
 

## Donate

**If you choose to donate, please remember to put your name into the box "your osu! name", so the donation can be linked to your account. It looks like you have to open the box first. The link to do that looks like this:**

![](https://omk.pics/1/q0XhF.png)

[![donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=7V2LJTVPCMKWC)

For more info check out the [[Donate]] page!

_Also, please note that [[donations are handled manually|FAQ#i-just-donated-now-where-are-my-freakin-donator-perks]], so it might take up to 3 days for the perks to apply._