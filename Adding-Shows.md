# Adding Shows.
### Step 1
Acquire the show/season/episode(s). In this example we will use [The Grand Tour](https://www.youtube.com/watch?v=kLtpcxtk4HI).

Currently leum will read each file in the directory and find the Episode number. Make sure your video files contain the episode number. Here is a good example ```The.Grand.Tour.S01E10.720p.WEBRiP.x265.ShAaNiG.mp4```.

Also make sure the devices that you want to use leum on support playing the file format (and the bitrate). MKV or AVI usually won't work on most mobile devices however mp4 is widely supported.

Store the show in a directory accessible through the web server. Or create a symlink. Whatever you do you MUST be able to access these files through the same web-server as leum-lite.
### Step 2
Go to the _leum-lite/shows/_ directory and create a new directory with the same name of your show.
The title must be URL safe, try to use only lowercase characters and hyphens. Example:
```the-grand-tour```

Leum requires an image called ```cover.jpg``` this is used to identify the shows in the browser. To keep the layout from braking you'll need have one. Make sure you use the same aspect ratio for each show to keep it consistent, A good search query is '[show name] DVD cover.'

Leum will randomly pick a file starting with ```hero``` as a background image. Find some pretty background images and make sure they start with hero. These are not required.

### Step 3
Create the show's json file in this directory with the same name E.g ```the-grand-tour.json```.
[Example file](https://raw.githubusercontent.com/Those45Ninjas/leum-lite/master/shows/the-grand-tour/the-grand-tour.json).

And modify it to suit your show. [Click here](https://github.com/Those45Ninjas/leum-lite/wiki/Adding-Shows) for the structure of this file.