We now have the ability to play music from vehicles and backpacks!

In issue https://github.com/Saborknight/2bnb-extras/issues/43 we implemented an entire library of select songs contributed by our members, in preparation for implementing the functionality necessary to have a music radio in our vehicles and on our backpacks. Luckily, we found a mod that already does this and simply made everything compatible with that mod. 

This means, there is a specific set of things that need to be done to add more music to the library.

# How to add new Music
## 1 - Collect the music files
Collect the music files of the songs you want in the library. They MUST be:

1. in `.ogg` format (You can convert them using this website: https://convertio.co/mp3-ogg/, or if you have Adobe Premiere Pro or Adobe Media Encoder you can use this plugin: https://github.com/fnordware/AdobeOgg)
1. named correctly: `title_of_song_-_name_of_artist.ogg` (Spaces MUST be replaced with underscores `_` and special characters removed)
1. (Optional) organised into themes by putting them in a folder with the theme name. I.e. vietnam era music goes into the `Vietnam` folder

## 2a - Fill out the details (For up to 2 songs)
For adding more than 2 songs, skip this section and go to [2b - Fill out config](#2b---fill-out-config-for-more-than-2-songs).

In order for Arma 3 to understand certain things about the file, it needs to know the following things:

1. Title
1. Artist
1. Theme - This can be any random word, currently we have "vietnam", "march" and "other"
1. Duration (in seconds)

## 2b - Fill out config (For more than 2 songs)
If you have no more than 2 songs to add, skip this section and go to [3 - Sending us the songs](#3---sending-us-the-songs).

If you have more than two songs to add, you must complete the below config yourselves.

Simply copy the below template and fill in the details that are in square brackets `[]` for each song, making sure "List 1" is in one list, and "List 2" in a separate list:
```c
// List 1
class bnb_m_song_[title_of_song] {
	sound[] = {"x\bnb_m\songs\[theme\title_of_song_-_name_of_artist.ogg]", db+3, 1};
	tag = "klpq_musicRadio_v1";
	theme = "[Theme Name]";
	duration = [0];
	title = "[Title of Song]";
	artist = "[Name of Artist]";
	klpq_ignoreTrack = 0;
};

// List 2
class bnb_m_song_[title_of_song] {
	sound[] = {"x\bnb_m\songs\[theme\title_of_song_-_name_of_artist.ogg]", db+6, 1, 100};
	titles[] = {};
};
class bnb_m_song_[title_of_song]_vol0 {
	sound[] = {"x\bnb_m\songs\[theme\title_of_song_-_name_of_artist.ogg]", db+0, 1, 100};
	titles[] = {};
};
class bnb_m_song_[title_of_song]_vol1 {
	sound[] = {"x\bnb_m\songs\[theme\title_of_song_-_name_of_artist.ogg]", db+3, 1, 100};
	titles[] = {};
};
class bnb_m_song_[title_of_song]_vol2 {
	sound[] = {"x\bnb_m\songs\[theme\title_of_song_-_name_of_artist.ogg]", db+6, 1, 100};
	titles[] = {};
};
class bnb_m_song_[title_of_song]_loud_vol0 {
	sound[] = {"x\bnb_m\songs\[theme\title_of_song_-_name_of_artist.ogg]", db+0, 1, 500};
	titles[] = {};
};
class bnb_m_song_[title_of_song]_loud_vol1 {
	sound[] = {"x\bnb_m\songs\[theme\title_of_song_-_name_of_artist.ogg]", db+6, 1, 500};
	titles[] = {};
};
class bnb_m_song_[title_of_song]_loud_vol2 {
	sound[] = {"x\bnb_m\songs\[theme\title_of_song_-_name_of_artist.ogg]", db+12, 1, 500};
	titles[] = {};
};
```

An example for "The House of the Rising Sun" by "The Animals":
```c
// List 1
class bnb_m_song_the_house_of_the_rising_sun {
	sound[] = {"x\bnb_m\songs\vietnam\The_House_of_the_Rising_Sun_-_The_Animals.ogg", db+3, 1};
	tag = "klpq_musicRadio_v1";
	theme = "vietnam";
	duration = 259;
	title = "The House of the Rising Sun";
	artist = "The Animals";
	klpq_ignoreTrack = 0;
};

// List 2
class bnb_m_song_the_house_of_the_rising_sun {
	sound[] = {"x\bnb_m\songs\vietnam\The_House_of_the_Rising_Sun_-_The_Animals.ogg", db+6, 1, 100};
	titles[] = {};
};
class bnb_m_song_the_house_of_the_rising_sun_vol0 {
	sound[] = {"x\bnb_m\songs\vietnam\The_House_of_the_Rising_Sun_-_The_Animals.ogg", db+0, 1, 100};
	titles[] = {};
};
class bnb_m_song_the_house_of_the_rising_sun_vol1 {
	sound[] = {"x\bnb_m\songs\vietnam\The_House_of_the_Rising_Sun_-_The_Animals.ogg", db+3, 1, 100};
	titles[] = {};
};
class bnb_m_song_the_house_of_the_rising_sun_vol2 {
	sound[] = {"x\bnb_m\songs\vietnam\The_House_of_the_Rising_Sun_-_The_Animals.ogg", db+6, 1, 100};
	titles[] = {};
};
class bnb_m_song_the_house_of_the_rising_sun_loud_vol0 {
	sound[] = {"x\bnb_m\songs\vietnam\The_House_of_the_Rising_Sun_-_The_Animals.ogg", db+0, 1, 500};
	titles[] = {};
};
class bnb_m_song_the_house_of_the_rising_sun_loud_vol1 {
	sound[] = {"x\bnb_m\songs\vietnam\The_House_of_the_Rising_Sun_-_The_Animals.ogg", db+6, 1, 500};
	titles[] = {};
};
class bnb_m_song_the_house_of_the_rising_sun_loud_vol2 {
	sound[] = {"x\bnb_m\songs\vietnam\The_House_of_the_Rising_Sun_-_The_Animals.ogg", db+12, 1, 500};
	titles[] = {};
};
```

## 3a - Add the songs to your mission
Add the config above to your `description.ext` file and make sure the sound files are included in the mission folder.

If you want only a certain theme of music to be played in your mission, then include the below example in the mission init (can have multiple themes like in the above example):

```sqf
klpq_musicRadio_radioThemes = ["<your-random-theme>", "vietnam"];
```

You can also force the songs list by putting this in the mission init:

```sqf
klpq_musicRadio_radioSongs = ["<song_classname>","bnb_m_song_bad_apple"];
```

Or even just the beginning songs, and then let the mod play random songs thereafter:

```sqf
klpq_musicRadio_startRadioSongs = ["<song_classname>","bnb_m_song_bad_apple"];
```

> Note: This song list will begin playing as soon as the mission has started on the server. It doesn't care about whether or not someone has turned the radio on.

## 3b - Sending us the songs
Send a `@Mod Developer` a compressed archive of the songs and their details. You can use https://wetransfer.com/ if the file is too big to send over Discord.

Make sure the archive includes: 

1. The song files, in their themed folders
1. A text file called `Song Details.txt` with the information from [2a](#2a---fill-out-the-details-for-up-to-2-songs) or [2b](#2b---fill-out-config-for-more-than-2-songs) in there

# Existing themes
- march
- vietnam
- other