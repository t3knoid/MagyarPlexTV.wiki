Welcome to the MagyarPlexTV wiki!

This project is inspired by my need to listen to Hungarian. I am learning Hungarian, and there is nothing better for learning a new language than actually listening to it. I'd like to be able to watch it on TV using my Plex server. This is also a good way for me to learn how to write a Plex plug-in.

# Resources
During my initial search for streamed live Hungarian TV, I stumbled into the following website that lists Hungarian channels, https://wwitv.com/television/97.htm. The list has links to the specific channel's stream. Using Chrome's developer tools, I was able to isolate the code that does the actual video streaming.

# Types of streams
From what I can tell, there are two types of stream. One is played by an embedded player in the source server. The other is played using Flowplayer. The latter is a bit more complicated in that the actual URL of the stream is obfuscated. Whereas the playback URL of the former was easily found.
