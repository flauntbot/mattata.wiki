# Welcome to the mattata wiki!

General documentation - braindump

Differences from upstream mattatabot:
* requires forked tg bot library
* different requirements altogether, really
* in fact, requirements are all available as debian packages (although not in any well-known repository, I will add instructions in a moment)
* compatible with more lua versions out of the box; designed for luajit
* Lots of plugins disabled or rejigged (very little added)

Future goals:
* rewrite the part of the addsticker command which uses `LyoSU/quote-api`. Nothing wrong with it, just clashes with my philosophy of not having extra processes running and isn't expressly designed for our use-case
* add readme, lol
* transition to debian package instead of `git clone` install (need to wrangle config files and service definitions first)
* more verbose and comprehensive error info (I think I broke some, too)
* more readable language string property names
* more abilities to delete or export your data in/from the bot (save your quotes, or delete your old slaps... be forgotten...)
* completely reimplemented AI features
* less dependence on external APIs (drawtext?)
* more documentation?

Current deployment:
Awkward, stumbling, unplanned deployment at https://t.me/mafflebot which you are welcome to try out or add to groups.

Finally:
Thanks to everyone involved in this bot so far. wrxck has put so much of his life into it, and it shows. We stand on the shoulders of giants.