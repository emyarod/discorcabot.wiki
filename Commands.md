# Bot commands

All commands are prefixed with `.`

Arguments enclosed in angle brackets (**`< >`**) are **required**, while arguments enclosed in square brackets (**`[ ]`**) are optional. A bar (**`|`**) denotes a multiple choice argument. Any argument with an at sign (**`@`**) must be a Discord user mention.

# Emotes module

The emotes module allows rudimentary usage of Twitch.tv emotes.

### Choose emote

```
<emote code>
```

Prompts the bot to respond with the emote that corresponds to the inputted emote code

# Instagram module

The Instagram module allows the bot to return the most recent post by an Instagram user, along with the caption and post details (if applicable). If the post is an image, the bot will directly attach the image to its reply. Otherwise, the bot will provide a direct link to the video.

The bot scrapes the provided user's Instagram profile page for `<script>` tags containing public account info, then maps them in an array. After singling out the `<script>` containing the `window._sharedData` object, the bot can determine whether or not the given user has posted to Instagram as well as if the user's profile is viewable to the public. If the user has posted media and does not have a private profile, the bot will extract the details of the user's most recent post.

### Recent post lookup

```
.ig <Instagram username>
```

Returns the most recent public post by an Instagram user.

**Arguments:**

* `<Instagram username>` the username of an Instagram user for the bot to look up

# Last.fm module

The Last.fm module allows the bot to retrieve statistics and information on artists and users in Last.fm's database. When retrieving user info, the bot checks its local database to see if any stored usernames or unique Discord IDs match up with known Last.fm handles before making a request to the Last.fm API.

---

### Similar artists

```
.similar <artist>
```

Returns a list of similar artists as well as a percentage value of how closely the artists match, according to Last.fm.

**Arguments:**

* `<artist>` an artist to compare on Last.fm

---

### Artist description

```
.getinfo <artist>
```

Returns Last.fm's biography on the given artist.

**Arguments:**

* `<artist>` an artist to look up on Last.fm

---

### Add to local database

```
.addlfm <Last.fm username>
```

Adds an entry in discorcabot's database, linking your unique Discord ID to the provided Last.fm accounts.

**Arguments:**

* `<Last.fm username>` The Last.fm account to be linked to a Discord account

---

### Now playing

```
.np [@Discord user | Last.fm handle]
```

Returns the currently playing or most recently scrobbled track on the associated Last.fm account. If no argument is provided, discorcabot will look up its local database to see if the command caller is linked to a Last.fm account, and then fetch the data from Last.fm.

**Arguments:**

* `[@Discord user]` (optional) Check the currently playing or most recently played track of another Discord user who has a Last.fm account connected via Discorcabot

* `[Last.fm handle]` (optional) Check the currently playing or most recently played track of a Last.fm user

---

### Weekly charts

```
.charts [@Discord user | Last.fm handle]
```

Returns the given user's top five most played artists in the last seven days on Last.fm. If no argument is provided, discorcabot will look up its local database to see if the command caller is linked to a Last.fm account, and then fetch the data from Last.fm.

**Arguments:**

* `[@Discord user]` (optional) Check the currently playing or most recently played track of another Discord user who has a Last.fm account connected via Discorcabot

* `[Last.fm handle]` (optional) Check the currently playing or most recently played track of a Last.fm user

# Translation module

The translation module runs a query through Microsoft Translator and outputs a translation in the user's language of choice.

### Text translation

```
.tr <input language code>:<output language code> <text to translate>

.tr auto[:output language code] <text to translate>

.tr <text to translate>
```

Translates the input text into the output language of choice. If the output language is not specified, the translator defaults to English output.

If the input language is `auto`, the bot will automatically detect the language of the input text, then output the translated text in the language of the user's choice. Also provides a link to an mp3 audio stream of the translated text.

**Arguments:**

* `<input language code>` The language code of the text you wish to translate

* `<output language code>` The language code for the output after translation

* `<text to translate>` The text to be translated

# Turntable module

The turntable module allows everyone in a given voice channel to interactively share and listen to music. Users can listen to the same tracks at the same time, while voting on tracks that are loved or unloved.

### Join channel

```
.dj join
```

Calls the bot to enter yout voice channel

---

### Leave channel

```
.dj part
```

Removes the bot from your voice channel

---

### Print queue

```
.dj list
```

Prints the current queue

---

### Clear queue

```
.dj clear
```

Empties the current queue

---

### Now playing

```
.dj np
```

Prints the currently playing track

---

### Pause

```
.dj pause
```

Pauses audio playback

---

### Resume

```
.dj resume
```

Resumes audio playback

---

### Skip track

```
.dj skip
```

Casts a vote to skip the current track

---

### Volume control

```
.dj volume <integer>
```

Sets volume to the given value (must be between 0 and 100)

---

### Play media

```
.dj play <URL | search query>
```

**Arguments:**

* `<URL>` A URL to media for the bot to play back. The bot supports playback from sites listed [here](http://rg3.github.io/youtube-dl/supportedsites.html)

***OR***

* `<search query>` A query to YouTube for the bot to play back the top result

---

### Search for media

```
.dj search [platform] <search query>
```

**Arguments:**

* `[platform]` The platform from which the bot can search. Either `SoundCloud` (or `sc`) or `YouTube` (or `yt`) supported currently. Defaults to YouTube search if no platform is explicitly mentioned

* `<search query>` A query to the chosen platform for the bot to display the top results for you to choose

# Twitter module

The Twitter module allows the bot to return the most recent tweet by a Twitter user. The bot users Twitter's API to retrieve tweet details for the given Twitter handle, provided that the user is not

### Recent tweet lookup

```
.tw <Twitter handle>
```

Returns the most recent tweet by the given user if the account is not protected.

**Arguments:**

* `<Twitter handle>` the username of the Twitter account to look up

# YouTube module

The YouTube module allows the bot to return the top search result for a user's query.

### YouTube search

```
.yt <search query>
```

Returns the top search result for the provided query.

**Arguments:**

* `<search query>` A query to YouTube for the bot to obtain the top result