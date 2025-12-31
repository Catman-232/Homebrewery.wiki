<sup>This page was up to date as of version 4.6.40</sup>\
Generally speaking, 96kbps OGG sounds as good as 128kbps MP3.\
Ideally use Mono when using SFXs for Homebrewery, otherwise you can make Music Stereo and Sound Effects Mono when using them for other things like ModAudio.\
It is worth noting that we're aiming to optimise file size here. RAM usage from non-streamed audio is dependent only on the sample rate and channel count.

---
### FFMPEG
Before we start, you'll want to get FFMPEG first: https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.7z \
Extract the zip and put the "bin" folder somewhere permanent, since we'll be using the path to it for the Environment Variables.

---
### Batch Scripts
You'll need these batch script files, you can either paste them into a text editor and save them as .bat or download this: [Batch Scripts.zip](https://github.com/user-attachments/files/24394061/Batch.Scripts.zip)

**MP3 -> OGG (Mono)**
```bat
@echo off
echo on
for %%a in (%*) do ffmpeg -i %%a -vn -map_metadata -1 -acodec libvorbis -b:a 96k -ac 1 "%%~na.ogg"
pause
```

**MP3 -> OGG (Stereo)**
```bat
@echo off
echo on
for %%a in (%*) do ffmpeg -i %%a -vn -map_metadata -1 -acodec libvorbis -b:a 96k -ac 2 "%%~na.ogg"
pause
```

---
### Setup
Open "System Properties" by using Run (or Windows+R) -> ``sysdm.cpl``\
Click the "Advanced" and then "Environment Variables" at the bottom right. There should be a listing called "Path" in both boxes.

When a path to a program is added to this variable, it acts as a CMD shortcut to it, allowing you to use the exe from anywhere (which is important since CMD always has an active directory of somewhere, and anything you try to do is relative to that).

So with the Path variable selected, click "Edit...", in the popup window click "New" and then paste into it the path to the folder that you put FFMPEG into, in my case the folder is just called FFMPEG and it's in my Documents: ``So the path is just C:\Users\Catman\Documents\ffmpeg``\
Putting it in User Variables should be fine enough.

### Optimising the Audio
Once you're done with setup, you should then be able to drag and drop audio files onto the .bat files wherever you've got them, and they will do the job and put the converted files right next to the originals. Where you put the bat scripts doesn't matter like FFMPEG, but I'll suggest putting all of these together in a folder to keep yourself organised.

Should note that you should only use these scripts on MP3s, using them on OGGs or other file formats will probably break. Homebrewery only supports MP3 an OGG anyway.