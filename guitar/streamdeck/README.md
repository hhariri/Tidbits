# Stream Deck profile for GarageBand

A Stream Deck profile I use to control GarageBand on the Mac while recording guitar on my own. One press to record, stop, throw away a bad take and go again, without reaching for the keyboard with a guitar in my hands.

![Button layout](preview.png)

## What you need

- An Elgato Stream Deck with 15 keys (Stream Deck MK.2 or the original 15-key model)
- Stream Deck app 8.0 or later
- GarageBand on macOS

Got a different model? You can still use the icons and build the layout yourself from the table below. It takes about ten minutes.

## Install

1. Download `GarageBand.streamDeckProfile`.
2. Double-click it. The Stream Deck app opens and asks to import it.
3. Give the Stream Deck app permission to send keystrokes. Go to **System Settings > Privacy & Security > Device Control** (it's called **Accessibility** before macOS 27), add **Stream Deck** and switch it on. Then quit and reopen the Stream Deck app.
4. Open GarageBand and click into the project window. The profile switches in automatically when GarageBand is in front.

If every key shows a yellow warning triangle when you press it, step 3 didn't take. Remove Stream Deck from the list with **-**, add it back with **+**, and restart the app.

## The layout

| | Key 1 | Key 2 | Key 3 | Key 4 | Key 5 |
|---|---|---|---|---|---|
| **Top row** | Record / Stop | Play / Stop | Go to start | Retake | Undo |
| **Middle row** | New audio track | Delete track | Duplicate track | Arm track | Monitoring |
| **Bottom row** | Metronome | Count-in | Cycle | Delete clip | Save |

| Key | What it does | Shortcut |
|---|---|---|
| Record / Stop | First press records, second press stops recording and playback | `R`, then `Space` |
| Play / Stop | Start or stop playback | `Space` |
| Go to start | Jump to the start of the project | `Return` |
| Retake | Stops the take, throws it away, jumps to the start and records again | `Space`, `⌘Z`, `Return`, `R` |
| Undo | Undo | `⌘Z` |
| New audio track | Add an audio track | `⌥⌘A` |
| Delete track | Delete the selected track | `⌘Delete` |
| Duplicate track | Duplicate the selected track | `⌘D` |
| Arm track | Record enable on the selected track | `⌃R` |
| Monitoring | Hear yourself through the selected track | `⌃I` |
| Metronome | Click on or off | `K` |
| Count-in | Count-in on or off | `⇧K` |
| Cycle | Cycle mode on or off | `C` |
| Delete clip | Delete the selected region | `Delete` |
| Save | Save the project | `⌘S` |

## A few things worth knowing

- **Only press Retake while you're recording.** If you press it when GarageBand is stopped, it starts playback and undoes your last edit instead.
- **Record / Stop can get out of step** if you stop with a different key or the keyboard. Press it once and it's back in sync.
- **Delete track removes the whole track.** For a single bad take, select the clip and use Delete clip.
- **Turn Count-in on.** It gives you a bar to get your hands back on the guitar after pressing Record.
- **For solos, turn Cycle on** and keep playing. GarageBand keeps each pass as a separate take, and you pick the best one afterwards.

## Using the icons on their own

The `icons` folder has every key as a 144×144 PNG, numbered in layout order. `01a-record.png` and `01b-stop-recording.png` are the two states of the Record / Stop key. To use one, select a key in the Stream Deck app, click its image in the top-left of the settings panel and choose **Set from File**.

## Licence

MIT, same as the rest of this repo. See [LICENSE](../../LICENSE).
