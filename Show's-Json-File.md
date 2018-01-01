* title: the title of the show, example "The Grand Tour."
* seasons: an array of seasons.
  * title: the title of this season. Usually it would be Season 1, Season 2, Season 3.
  * path: the system path of where the season is stored. (don't forget to escape the string.)
  * regex: the regex used to extract the 'episode-slug' from the filenames. [RegExr](https://regexr.com/) is an excellent site for creating this regex string. ```/(E[0-9])\\w+/``` will work if the episode slug is 'E' followed by digits.
  * quality: The 'quality' of the show. Example, if the season is 720p you could write ```720p```, ```HD```, ```Good```. I tend to use ```720p WebRip``` or ```1080p BRRip```.
  * format: The file format. This is to let users know what format the files are in. And could help identify issues with playback. If you wanted you could put the codec in here as well. Examples: ```mp4```, ```avi```, ```mkv``` ```mp4 h.264```.
  * episode titles: This is an array of titles to use for each episode. The key for each item in the array should match the slug extracted with the regex. If an episode does not match one of the keys the slug will be shown. Therefore this is not required.