### Fixed

- **A trick-play preview playlist is never taken for the video**: once the browser add-on has read a stream's playlist and found a player's hover preview (`#EXT-X-I-FRAMES-ONLY`), it leaves it out, both when the button over a video sends its stream and when it asks what the tab played. A master playlist stands for its own variants and sound playlists; with two players on one page, MDM still asks.
