# datafruits podcasts guide 
## 1. Find the file in the dumps folder

Its possible the date may be off by 1 due to timezone differences. There 🍏 are 🍊 many 🍍 fruits 🍓 in 🍐 the 🍌 `datafruits_dumps` 🍉 dorpbox 🍇 directory 🍋 If you can't find it, leave a comment on the `datafruits_podcasts` trello board 🏢 

## 2. Edit the files if necessary
### Installations
* [Windows install guide for `sox` 🧦](https://github.com/JoFrhwld/FAVE/wiki/Sox-on-Windows)
* [Windows libmp3](https://stackoverflow.com/questions/3537155/sox-fail-util-unable-to-load-mad-decoder-library-libmad-function-mad-stream#23939403)

Trim start/end for silence. You can use the command line program `sox` to do this.
```
sox infile.mp3 outfile.mp3 silence 1 0.75 0.1% 1 0.75 0.1% : newfile : restart
```

Here is a small script I wrote to do this quicker.
```
#!/bin/bash     
# usage: trim_silence.sh datafruits-live-alptrack-0720818.mp3                                                                                                                                                           
filename=$(basename -- "$1")                                                                                                                                               
extension="${filename##*.}"                                                                                                                                                
filename="${filename%.*}"                                                                                                                                                  
# echo $filename                                                                                                                                                           
output_filename="${filename}_trimmed.${extension}"                                                                                                                         
# echo $output_filename                                                                                                                                                    
sox $1 $output_filename silence 1 0.75 0.1% 1 0.75 0.1% : newfile : restart                                                                                                
```

Combine the files into one if there were any dropouts/disconnects. You can use `sox` to do this. e.g.:
```
deploy@streampusher:~/datafruits$ ls -lha datafruits-LIVE\ --\ creshord\ -\ 09-06-2018\,\ 2*
-rw-r--r-- 1 deploy deploy  46K Sep  6 18:59 datafruits-LIVE -- creshord - 09-06-2018, 22:59:41.mp3
-rw-r--r-- 1 deploy deploy 3.0M Sep  6 19:02 datafruits-LIVE -- creshord - 09-06-2018, 22:59:43.mp3
-rw-r--r-- 1 deploy deploy 2.9M Sep  6 19:06 datafruits-LIVE -- creshord - 09-06-2018, 23:02:59.mp3
-rw-r--r-- 1 deploy deploy 4.3M Sep  6 19:10 datafruits-LIVE -- creshord - 09-06-2018, 23:06:08.mp3
-rw-r--r-- 1 deploy deploy 3.3M Sep  6 19:14 datafruits-LIVE -- creshord - 09-06-2018, 23:10:49.mp3
-rw-r--r-- 1 deploy deploy 5.1M Sep  6 19:19 datafruits-LIVE -- creshord - 09-06-2018, 23:14:20.mp3
-rw-r--r-- 1 deploy deploy 1.7M Sep  6 19:21 datafruits-LIVE -- creshord - 09-06-2018, 23:19:54.mp3
-rw-r--r-- 1 deploy deploy 1.4M Sep  6 19:23 datafruits-LIVE -- creshord - 09-06-2018, 23:21:42.mp3
-rw-r--r-- 1 deploy deploy 1.8M Sep  6 19:25 datafruits-LIVE -- creshord - 09-06-2018, 23:23:10.mp3
-rw-r--r-- 1 deploy deploy 1.4M Sep  6 19:26 datafruits-LIVE -- creshord - 09-06-2018, 23:25:03.mp3
-rw-r--r-- 1 deploy deploy 4.7M Sep  6 19:37 datafruits-LIVE -- creshord - 09-06-2018, 23:32:03.mp3
-rw-r--r-- 1 deploy deploy 3.3M Sep  6 19:40 datafruits-LIVE -- creshord - 09-06-2018, 23:37:11.mp3
-rw-r--r-- 1 deploy deploy  64K Sep  6 19:40 datafruits-LIVE -- creshord - 09-06-2018, 23:40:44.mp3
-rw-r--r-- 1 deploy deploy 3.8M Sep  6 19:44 datafruits-LIVE -- creshord - 09-06-2018, 23:40:48.mp3
-rw-r--r-- 1 deploy deploy 3.0M Sep  6 19:48 datafruits-LIVE -- creshord - 09-06-2018, 23:44:52.mp3
-rw-r--r-- 1 deploy deploy 423K Sep  6 19:48 datafruits-LIVE -- creshord - 09-06-2018, 23:48:05.mp3
-rw-r--r-- 1 deploy deploy 3.6M Sep  6 19:52 datafruits-LIVE -- creshord - 09-06-2018, 23:48:32.mp3
-rw-r--r-- 1 deploy deploy 3.7M Sep  6 19:56 datafruits-LIVE -- creshord - 09-06-2018, 23:52:25.mp3
-rw-r--r-- 1 deploy deploy 3.3M Sep  6 19:59 datafruits-LIVE -- creshord - 09-06-2018, 23:56:22.mp3
deploy@streampusher:~/datafruits$ sox datafruits-LIVE\ --\ creshord\ -\ 09-06-2018\,\ 2* ../datafruits-creshord-09062018.mp3

```

# File naming

Name files like this:

```
datafruits-artistname-MMDDYYYY
````

Eg:

```
datafruits-fengirskey-11242018
```

## 3. Upload to Streampusher
Uploads to [streampusher](https://streampusher.com/) can be made by clicking on the `Media` button. Then click on the `+ Add` button.



## Metadata

Fill in only the artist field with this format:
```
artist name - (guest mix, etc) - MMDDYYYY
```

## Artwork 🎨 

Find the artwork from the schedule page (even it was uploaded there). If you can't find it there it may be on the DJs twitter hopefully 💩 

## Tagging 🏷 

Tag tracks with genre/style names as much as possible. I want to make the podcasts searchable on the site this way. 
Avoid tagging with things like:
* the artist name etc. (you can already search by the artist name if you want, so this is pointless)
* location names (exceptions are maybe like "Detroit Techno" etc.)
* BPM (some people may disagree but, I really don't think "160" is a genre/style.)

## Add to the `podcasts` playlist on Streampusher

Click the `+` button next to the track.
This will ensure it shows up at [datafruits.fm/podcasts](datafruits.fm/podcasts)

## Upload to mixcloud ⬆️ 

Once the tags, artwork and metadata are saved, click the mixcloud upload button to export to mixcloud. Be sure the tags are saved first, because this will be exported to mixcloud as well.

## 4. Upload to soundcloud

This has to be done manually unfortunately. Follow the artwork/tagging guidelines as above. ☁️ 

If this podcast is part of a series (good morning datafruits, terrible tuesdays etc) add it to the appropriate playlist.