TI4-Streamer-Buddy provides web pages one can add to Twitch streams as a "Browser Source" layer.

### TI4-Streamer-Buddy

Download the streamer buddy app from [releases](https://github.com/TI4-Online/TI4-Streamer-Buddy/releases).

Run the app.  You can minimize the window, but buddy needs to stay running while the game is active.

### Tabletop Playground

Open the TI4 mod and start a game.  On the in-game console click "Streamer" then "Activate Buddy" to start sending game data to it.

### OBS

Add browser source, configure with one of the following (you can change the size later by right clicking and select "properties"):

##### Sidebar only:
1. Width: 600
1. Height: 2000
1. URL: http://localhost:8080/overlay/scenes/sidebar.html

##### Side and bottom bars:
1. Width: 2500
1. Height: 2000
1. URL: http://localhost:8080/overlay/scenes/side-bottom.html

Streamer Buddy **must** be running first, it serves the above URLs.  If it wasn't, start it then open "properties" on the browser source.  Scroll to the bottom and "refresh cache of current page".

### Twitch Studio

**(If not using OBS)**

When setting up your stream, click "Edit" on the "Gameplay" scene then "+ Add Layer".

Choose "Browser Source", then "Add".

Back on the scene editor stretch the browser source rectangle to the stream edges, then in the "Webpage" section on the right set the "paste link here" to be ONE of (bottom adds player resources display):

* http://localhost:8080/overlay/scenes/sidebar.html
* http://localhost:8080/overlay/scenes/side-bottom.html

Save the scene, you're ready to stream!