### Fixed

- **A trick-play preview playlist is never taken for the video**: the browser add-on skips `#EXT-X-I-FRAMES-ONLY` playlists (a player's hover preview) and prefers a master playlist to its variants and sound playlists when several stream loads are close together, both when the button over a video sends its stream and when it asks what the tab played.
