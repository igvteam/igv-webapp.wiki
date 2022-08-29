### # Design issues regarding integration of JuiceboxJS into IGV Web App
* The track can probably be auto-updated, rather than updated by explicit button push, and just function from the users perspective as a normal track. The idea here is the track doesn’t need the Hi-C map to function.
* Perhaps loading a “.hic” file from the tracks menu opens a Juicebox map and the associated track, the Juicebox map view being an alternative view
* Following this thinking, perhaps we can have multiple Juicebox maps/tracks open at a time.It seems a bit arbitrary to limit to 1.
* There is another “alternative” view that has been close to ready for years, the “sashimi” view.  It has its own Github project. As with Juicebox maps there could be multiple sashimi renderings which are effectively alternative views of BAM tracks
* And of course we have the circular view
* So we have potentially a lot of popup alternative views, maybe some kind of tool tray to collapse them into would be useful?
* This is a lot. We should think about some interim steps and a gradual path to get there. One alternative - which would not require the tool tray - would be to let the Juicebox map view be closed and re-opened from the associated track menu





