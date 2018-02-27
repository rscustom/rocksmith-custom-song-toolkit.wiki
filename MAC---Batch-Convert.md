# Batch convert PC songs
When I obtain songs that are in PC format, and I want to convert them all automatically, I am using the following script.

## Prerequisites
* Buy Rocksmith 2014 on Steam
* Download the [latest release](https://github.com/rscustom/rocksmith-custom-song-toolkit/releases) (stable or not)
* Make sure you have installed [Mono Framework](http://www.mono-project.com/)
* Make sure you have bought at least a DLC from steam, and note its appId from the list here: https://github.com/rscustom/rocksmith-custom-song-toolkit/blob/master/RocksmithToolkitLib/RocksmithToolkitLib.SongAppId.xml

You can then execute the following script (make sure to change the first variables accordingly to your specifics)
```bash
songFolder=~/Downloads/songs
rocksmithToolkitLocation=~/Downloads/RocksmithCustomSongToolkit.app
appId=492987

# Delete already existing mac songs which do not work
find $songsFolder -name "*_m.psarc" -exec rm {} \;

# Convert the songs
find $songsFolder -name "*_p.psarc" -exec mono $rocksmithToolkitLocation/Contents/Resources/cdlcconverter.exe --sp Pc --tp Mac --appid $appId -i {} \;
```