## Questions
### Where should I save my mp3s?

When you download a song find where it was saved to (you can search for the filename), then move it into your project folder.  For example, my project folder is `wk-jukebox` and my mp3 files live within an `mp3` folder, so the full path is `nycda-work/wk-jukebox/mp3/my_song.mp3`.

### How should I provide the files to the audio tag?

At first, you can hardcode the files into your JavaScript function changing the `src` of the `audio` tag.  Later, you'll want to try loading an `Array` of song data.  Another technique can involve storing the song data within the HTML -- for example in attributes within buttons (or an similar element) controlling the player.