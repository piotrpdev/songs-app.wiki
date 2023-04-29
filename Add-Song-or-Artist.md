## Instructions

To add a song/artist to the system, select option 1 in their respective menu and fill out details about them.

You will be asked for one of the following:

### Song

- songTitle - The title of the song.
- songRating - The rating of the song, where 1 is the lowest and 5 is the highest rating (inclusive).
- songGenre - The genre of the song.
- isSongExplicit - A flag indicating whether the song is explicit or not.

> These will be filled out automatically in the background:
> - updatedAt - The date and time the song was last updated, defaulting to the current date and time.
> - createdAt - The date and time the song was created, defaulting to the current date and time.

### Artist

- name - The name of the artist or band.
- foundedDate - The date when the artist or band was founded or formed.
- genres - A list of genres that the artist or band is associated with.

## Outcomes

If everything works successfully, you will be given a confirmation and shown the song/artist.

If something goes wrong (when you enter an invalid value for example), you will be prompted to enter a correct value.

## See also

If you want to store and/or retrieve your songs, see the wiki section on [_"Persistence"_](https://github.com/piotrpdev/songs-app/wiki/Persistence).