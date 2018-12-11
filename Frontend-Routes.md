# Component Overview
* `Root`
  * `App`
    * `NavBar`
    * `Main Components` (listed below)
    * `Footer`

# Main Component Routes

* `/login` - `SessionForm`
* `/signup` - `SessionForm`
* `/` - `MovieIndex`
* `/watch/:movieId` - `MovieShow` (when watching a movie??)
* `/search` - `SearchIndex` - Can search movie AND genre... Does it need separate components? (`/search/genre`? or just use one for both...)
* `/lists` - `ListIndex`
  * `/lists/:id` - `ListShow`
