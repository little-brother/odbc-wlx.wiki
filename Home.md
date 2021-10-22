# Filters
* Use ABC as a column filter to find rows containing "ABC"
* Use =ABC to find rows with column values equal to "ABC"
* Use !ABC to find rows without "ABC"
* Use >N or <N to find rows with more or less N

# Hot keys
| Key | Description |
|-----|----------------|
|Ctrl + Mouse wheel| Change font size |
|Tab | Switch focus to the next control | 
|Ctrl + Tab | Switch focus to the previous control |

# Settings
Check `odbc-wlx`-section in `c:\Users\%User%\AppData\Roaming\GHISLER\lsplugin.ini`
| Key | Default|
|-----|--------|
|font|Arial|
|font-size|16|
|splitter-width|200|
|max-row-count|0 (unlimited)|
|max-column-width|300|

# Performance cons
Because of ODBC doesn't support `limit ... offset ...`-clause, the full table read into memory each time and therefore the plugin is not supposed to be used for large tables (1KK+ rows).

# CSV
If your csv-files have another delimiter e.g. `;` or `TAB`, you should provide `schema.ini` file to correct parsing.<br>
Also you can set encoding.<br>
Below an example of this file with default `UTF8`-codepage.
```
[default]
Format=Delimited(;)
CharacterSet=65001

[utf16le.txt]
ColNameHeader=True
Format=CSVDelimited
MaxScanRows=25
CharacterSet=1200
...
```

# Data Source Name files (*.dsn)
To create dsn file use ODBC Data Source Administrator (`Win + R` > odbcad32).<br>
The dsn file is a simple ini-file like below
```
[ODBC]
DRIVER=Microsoft Access Driver (*.mdb, *.accdb)
UID=admin
UserCommitSync=Yes
Threads=3
SafeTransactions=0
PageTimeout=5
MaxScanRows=8
MaxBufferSize=2048
FIL=MS Access
DriverId=281
DefaultDir=D:\DBS
DBQ=D:\DBS\Example.mdb
```
You can create these files to any RDBMS if you have appropriate ODBC driver e.g. [MySQL](https://dev.mysql.com/downloads/connector/odbc/), [PosgreSQL](https://odbc.postgresql.org/), [Mongo](https://github.com/mongodb/mongo-odbc-driver/releases) to view remote DBMS. 

# How to build
```
set "dir=%cd%"
echo %dir%

rem 32bit, mingw64
pushd c:\mingw64\mingw32\bin
c:\mingw64\mingw32\bin\i686-w64-mingw32-gcc.exe -Wl,--kill-at -shared -static %dir%/main.c -o %dir%/odbc-wlx.wlx -m32 -s -Os -lgdi32 -lcomctl32 -lodbc32

rem 64bit, mingw64
pushd c:\mingw64\mingw64\bin
c:\mingw64\mingw64\bin\x86_64-w64-mingw32-gcc.exe -Wl,--kill-at -shared -static %dir%/main.c -o %dir%/odbc-wlx.wlx64 -m64 -s -Os -lgdi32 -lcomctl32 -lodbc32
```