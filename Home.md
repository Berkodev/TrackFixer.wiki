## What is this?
A Python script I wrote a few years ago that fixes incorrect or missing metadata on MP3 files (ID3).

## Why?
When downloading MP3 files I often find them missing important metadata, i.e Artist Name, Track Number, etc. Missing MP3 metadata can be very annoying when trying to listen to the music on any MP3 player, as often the player will play album tracks in the wrong order, or won't be able to attribute the tracks to the correct artists.

After dealing with this nuisance for a few years manually (editing the files' metadata myself), I decided to write a Python script to fix it automatically.

## How?
The script asks the user for the artist and album name and queries the Spotify API (used to be Wikipedia) for the correct metadata for that album, after which, it attempts to fix the tracks' metadata by correlating track name to file name (which, sadly, does not always work).
I've used Python library eyeD3 for editing the ID3 header (MP3 file metadata).

## Prerequisites
* Python2.7 interpreter
* eyeD3 python library (can be found on Pypi)

### Disclaimer
I have only ever used this script to fix files obtained through legal methods (either free distributions of music or online purchase). I do not promote downloading music illegally and will not be held responsible for any damaged caused by either this script or files it was ran on. Use it your own risk!

Otherwise, feel free to borrow anything from the code and pull request.