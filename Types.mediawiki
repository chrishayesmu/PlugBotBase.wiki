== Media ==

{|
! Key
! Type
! Meaning
|-
| author
| String
| plug.dj's guess at what the author of the media is.
|-
| contentId
| String
| The ID of the media. For videos from YouTube, this is the video ID.
|-
| durationInSeconds
| Integer
| The duration of the media, in seconds.
|-
| fullTitle
| String
| PlugBotBase's attempt to reconstruct the full title of the media.
|-
| title
| String
| plug.dj's guess at what the title of the media is.
|}

"Media" is the term for a song or video being played via plug.dj.

When plug.dj starts playing media, for some reason it decides to try splitting the media's title by looking for a hyphen in the text. This can lead to ridiculous results if you play media that isn't listed as "Artist - Title". So, PlugBotBase attempts to reconstruct the media's original title, which is available in the "fullTitle" attribute.

== Score ==

{|
! Key
! Type
! Meaning
|-
| grabs
| Integer
| How many grabs the media received.
|-
| listeners
| Integer
| How many people were listening to the media. (It's unclear if this is total listeners, listeners only as the song ends, or some other measure.)
|-
| mehs
| Integer
| How many mehs the media received.
|-
| wasSkipped
| Boolean
| Whether or not the media was skipped, either by the user or by a moderator.
|-
| woots
| Integer
| How many woots the media received.
|}

== User ==
