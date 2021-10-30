# Dependencies

## Proper way on debian (ubuntu) system (for now):
Do not attempt this if you don't use Linux as a daily driver. Try the other way, if that's you.
You will need dh-lua to assemble these packages ;-)
1. Create an empty directory somewhere, preferably `/tmp`. I mean it. You do not what to keep this.
2. In your new temporary directory, download the source packages for the dependencies, by saying `dget -u https://archive.chris-nz.com/pool/main/l/lua-telegram-bot/lua-telegram-bot_1.10.4.dsc https://archive.chris-nz.com/pool/main/l/lua-html-entities/lua-html-entities_1.3.1-2.dsc https://archive.chris-nz.com/pool/main/l/lua-multipart-post/lua-multipart-post_1.3-1.dsc`
3. In each of the three new directories, run `debuild -us -uc` to create the new packages in your cool temporary directory
4. In said directory, say `dpkg -i *.deb`
5. You don't need the directory any more, delete it if you want
6. If you want the rest of the deps for (this fork of) mattata, run `./install.sh`. It'll just run some apt commands. Everything should be OK :-)

## Lame ways:
* `apt install https://archive.chris-nz.com/pool/main/l/lua-telegram-bot/lua-multipart-post/lua-multipart-post_1.3-1.deb` (and the other 2 packages mentioned above: `lua-html-entities` and `lua-telegram-bot`), then jump to step 6 above
* OR
* Install the sources.list line and signing key for the repository and install from there (check `/`), then jump to step 6
* OR
* Install those 3 things by hand (in your system or in the mattata directory) or with luarocks, then jump to step 6

## BONUS
If you want backups (eg through crontab) then you need to install the ruby gem `redis-dump`.

## To add text as stickers
Deploy https://github.com/LyoSU/quote-api - `/addstickers` command tries to call it on `localhost:3000` ... OR forget about that and use Quotly?