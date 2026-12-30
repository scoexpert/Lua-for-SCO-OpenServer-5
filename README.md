# Lua for SCO OpenServer 5

A small, fast scripting language, useful when a job has outgrown a shell script.

This is Lua 5.5.1 (package 5.5.1a), packaged by SCO Expert and tested on OpenServer 5.0.5, 5.0.6 and 5.0.7. It needs nothing else installed.

**[Download Lua 5.5.1](https://github.com/scoexpert/Lua-for-SCO-OpenServer-5/releases/latest)** · [More SCO OpenServer 5 binaries](https://scoexpert.com/guides/sco-openserver-5-binaries/)

## Install

Our 5.5.1 package is updated by the same commands. If you have our 5.4.7, read [Update from 5.4.7](#update-from-547) first.

As root, in an empty directory on the SCO machine, download the package with [our curl](https://github.com/scoexpert/curl-for-SCO-OpenServer-5):

```sh
/usr/local/bin/curl -LO https://github.com/scoexpert/Lua-for-SCO-OpenServer-5/releases/download/v5.5.1a/lua-5.5.1a-vols.tar.gz
```

Or download it on another machine and copy it over. Then, in the same directory:

```sh
gunzip -c lua-5.5.1a-vols.tar.gz | tar xf -
/etc/custom -i -z `pwd`/lua-5.5.1a-vols -p Scoexpert:LUA
/etc/custom -v strict -p Scoexpert:LUA
/usr/local/bin/lua -v
```

The third command should report 0 discrepancies, and the last one should show 5.5.1. If it doesn't, the reason is in `/var/adm/lua-ccs.log`.

## Update from 5.4.7

5.4.7 was a single file. Move it aside before you install, because the package won't replace it:

```sh
mv /usr/local/bin/lua /usr/local/bin/lua-5.4.7
```

Most scripts run unchanged. The change to look for is that, in Lua 5.5, a `for` loop can't change its own loop variable. Files made by `luac` 5.4 need compiling again.

## Use it

```sh
lua -e 'print("hello from " .. _VERSION)'
lua report.lua
```

A script can run other commands and read what they print:

```lua
for line in io.popen("who"):lines() do
  print(line:match("%S+"))
end
```

The full manual is at `/opt/K/Scoexpert/LUA/5.5.1a/share/doc/lua/manual.html`.

## What 5.5.1a corrects

Our first 5.5.1 package gave `math.sin`, `math.cos` and `math.tan` the wrong sign for about a quarter of the angles above 100 radians. The fault is in OpenServer's own maths library, so this package brings its own versions of them, and of powers.

## What's new since 5.4.7

- Runs on 5.0.5, where 5.4.7 couldn't start
- `io.popen` and `os.execute` work, so a script can run other commands
- Installs as a package, with the `luac` compiler and the manual

## Good to know

- **Modules:** ones written in Lua work with `require`. Ones written in C can't be loaded.
- **Limits:** files up to 2 GB and dates up to January 2038, as everywhere on OpenServer.
- **The earlier version** is still available as [Lua 5.4.7](https://github.com/scoexpert/Lua-for-SCO-OpenServer-5/releases/tag/v1.0.0).

## Check it

[test_thorough.lua](test_thorough.lua) in this repository runs 65 checks. The last line should say `65 passed, 0 failed`:

```sh
lua test_thorough.lua
```

## Remove

```sh
/etc/custom -p Scoexpert:LUA -r
```

## Source

`lua-5.5.1a-source.tar.gz` on the [release page](https://github.com/scoexpert/Lua-for-SCO-OpenServer-5/releases/latest) has the original source, which we didn't change, the corrected maths functions, and how it was built. The last two are also in [sco](sco).

## Licence

Lua is by the Lua team at PUC-Rio, and is free to use and share under the [MIT licence](LICENCE). The corrected maths functions come from musl, under [the same licence](sco/maths/MUSL.txt).
