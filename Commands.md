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