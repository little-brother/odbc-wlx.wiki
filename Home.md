# Filters
* Use ABC as a column filter to find rows containing "ABC"
* Use =ABC to find rows with column values equal to "ABC"
* Use !ABC to find rows without "ABC"
* Use >N or <N to find rows with more or less N

# Performance cons
Because of ODBC doesn't support `limit ... offset ...`-clause, the full table read into memory each time and therefore the plugin is not supposed to be used for large tables (1 million+ rows).

# CSV
If your csv-files have another delimiter e.g. `;` or `TAB`, you should provide `schema.ini` file to correct parsing. Also you can set encoding.<br>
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

# How to build
```
set "dir=%cd%"
echo %dir%

rem 32bit, mingw64
pushd c:\mingw64\mingw32\bin
c:\mingw64\mingw32\bin\i686-w64-mingw32-gcc.exe -Wl,--kill-at -shared -static %dir%/main.c -o %dir%/odbc-wlx.wlx -m32 -s -Os -lgdi32 -lcomctl32 -lodbc32

rem 64bit, mingw64
pushd c:\mingw64\mingw64\bin
c:\mingw64\mingw64\bin\x86_64-w64-mingw32-gcc.exe -shared -static %dir%/main.c %dir%/include/odbc3.c -o %dir%/odbc-wlx.wlx64 -m64 -s -Os -lgdi32 -lcomctl32 -lodbc32
```