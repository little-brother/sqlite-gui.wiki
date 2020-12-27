# Trojan warnings 
* [series.dll](https://www.virustotal.com/gui/file/51ad7435b59bde8692b49260a1c29928ee3a4a65bf57818ac8ad0bd5d7fe279e/detection) - 15 warnings
* [uuid.dll](https://www.virustotal.com/gui/file/0e3dfbc81f8969bec128c8b4bdd3059f7b0442fd827543856d1f21e953b81def/detection) - 37 warnings

Antiviruses don't like a small dll. This is a known [issue](https://github.com/little-brother/sqlite-gui/issues/3).

You could download [Code::Blocks 17](https://sourceforge.net/projects/codeblocks/files/Binaries/17.12/Windows/) (~200mb requires) and build dlls yourself.
```
cd ./extensions
gcc -I ../include -g -shared series.c -o series.dll -s -O
gcc -I ../include -g -shared uuid.c -o uuid.dll -s -O
```
Or simply remove these dll-s from app.

# prefs.sqlite 
Table | Description
------------ | -------------
prefs | User preferences such a window position, font attributes and etc.
recents | Recently opened databased.
history | Succeeded queries
gists | User saved queries
generators | Values for a data generator
refs | Quick references. Some of rows are builded automatically by foreign keys.
disabled | All disabled index and triggers are stored here
cli | Succeeded queries in a terminal
diagrams | Table's positions on diagrams

`prefs.sqlite` is an attached database `preferences`. Number values of `prefs`-table are stored in memory and overrided on exit. So their editing does not affect.

# How to build
  * sqlite3.dll + sqlite3.def
    ```
    cd ./include
    gcc -shared -Wl,--output-def=sqlite3.def sqlite3.c -o sqlite3.dll -DSQLITE_ENABLE_DBSTAT_VTAB -DSQLITE_ENABLE_COLUMN_METADATA  -s -O
    ```

 * libsqlite3.a
    ```
    cd ./lib 
    dlltool -d sqlite3.def -l libsqlite3.a -D sqlite3.dll
    ```
 * Extensions e.g. `json1`
    ```
    cd ./extensions
    gcc -I ../include -g -shared json1.c -o json1.dll -s
    ``` 
 * Use [Code::Blocks 17](https://sourceforge.net/projects/codeblocks/files/Binaries/17.12/Windows/) to build the app. 

# Are you need more topics?
Get into contact with me by email lb-im@ya.ru