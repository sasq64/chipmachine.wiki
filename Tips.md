* Playlists are plain text files and can be edited by hand; they recide in `$HOME/.config/chipmachine/playlists`
* You can show hits from only a single collection by toggling a collection filter. Either use **CTRL-I** to use the collection of the currently playing song, or type `\<name> ` to toggle by name (ie `\hvsc` followed by **SPACE** to show only music from the High Voltage Sid Collection
* You can edit `lua/screen.lua` if you want to change font, colors or layout of the main screen.
* Use **TAB** to toggle the command screen, which shows all available commands. Type letters to filter out commands, just like on the search screen.
* You can start chipmachine in _telnet_ mode with the `-X` argument. Now you can telnet to port _12345_ for a simple graphical text interface. You can connect several peers, and it even works from a C=64!
* You can press **CTRL-D** to copy the current song to your `Downloads` directory.
* There are several _shuffle_ commands that creates random playlists from a given composer, given collection, given format etc. Check the command screen.
* For available shoutcast radio stations (like Scenesat) search for _SHOUTCAST_.
* The scroll text will show relevant meta data; _STIL info_ for HVSC songs, _Comments_ for MP3s, _RSS meta data_ for Podcasts, _Instrument names_ for MODS etc.