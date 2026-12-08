![Logo](icon.png)

Credits to [cmccambridge/ocrmypdf-auto](https://github.com/cmccambridge/ocrmypdf-auto)

## Prepare
go to ssh / terminal and create the following directories:

``` bash
mkdir /share/ocrmypdf-auto/
mkdir /share/ocrmypdf-auto/input  # incoming pdfs (from scanner)
mkdir /share/ocrmypdf-auto/output # outgoing pdfs
mkdir /share/ocrmypdf-auto/archive # archive (never tested)
chmod 777 /share/ocrmypdf-auto/ -R
```
## Infos

*  All files are stored in `/share/ocrmypdf-auto/(input|output|archive)`
*  Environment-Variables are prepared, for details see at [source](https://github.com/cmccambridge/ocrmypdf-auto)
*  If the addon crash with inotify exception, the directory creation didn't work
