Welcome to the Freplayer wiki!

# How to change the program 
In the script i have comments in it for instance user error 

```
# Gives user an error saying that if mpv is not installed
if ! which mpv >> /dev/null; then
        echo "mpv is not installed"
        exit

else
        continue

fi      
``` 
you can change this to be any media player like vlc or whatever you want to use i have it on mpv because that is what i use

```
# prints the playlist you want to play this can be changed to what you want 

printf "c, Play Country Playlist $s\n"
printf "r, Play Rockers Playlist $s\n"
printf "m, Play mix Playlist $s\n"

``` 
This gives you info about what you want to play for instance type r for play Rockers 
But you can of course change this 

for instance

`printf "p, Play Popperss Playlist $s\n"`

ask an example 

and so on