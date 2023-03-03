# ping
Check bot reactivity by sending command response time in ms.
# invite
Generate an invitation link for the current server.
### options
- `channel` : setup the channel invited users will land in.
# hours
Save an activity and its duration to database.

Generate an embed with buttons for minutes, hours, title and description setup
# gethours
Retrieve all user registered activities and duration. Sends a CSV file.
# music
Play music in a voice channel
## Subcommand
### play
Command to start playing music
#### twitch
Play twitch stream soundtrack
#### Spotify
Play track / album / playlist from spotify
#### Youtube
Play youtuve video soudtrack 
### search
#### twitch
Search twitch streamers
##### options
- search : query to search on twwitch
- langage : the langage of the streamer (noww available : english, french, spanish)
- live : if the user is in live right now
- limit : the number of user to fetch
### loop
Set the loop mode
#### options
- off : set off the loop mode
- track : loop the current song
- queue : loop the current queue
- random : loop in the queue and pick a random song
### pause
Pause or resume the actual track
#### options
- mode : Pause or resume the actual song
### queue
Display the queue of the guild
#### options
- page : the queue command send a message with 10 song. If the queue has more than 10 song you can change the pages
### remove
Remove a song from the queue
#### options
- index : the index of the song to remove
### skip
Skip the actual song
### stop
Stop the music in the guild
### volume
Change the volume or get it
#### options
- volume : set the volume between 0 and 100