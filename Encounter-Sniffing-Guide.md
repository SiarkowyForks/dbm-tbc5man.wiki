## Synopsis

DBM relies heavily on combat log events to provide its timers and warnings. In
order to program these properly, several encounter sniffs might be needed to
extract usable timing data & other info of interest.

A sniff is basically a combat log dump done while running a raid instance,
preferably segmented into separate boss attempts, be it failed or successful.
Such a dump is then processed separately with simple data mining methods,
so that the accurate timing of events becomes known (where possible).

This guide describes how to sniff encounters in a way usable for DBM development.


## Preparation

While the game client contains an in-built combat log dumping feature, it has
a severe limitation in that there is no boss yells or emotes included. DBM
uses these to track pulls and phase switches, among others.

Because of that, a dedicated event dumping addon will be used, called [Incident](https://github.com/SiarkowyDevKit/Incident).
Make sure to install the latest [release](https://github.com/SiarkowyDevKit/Incident/releases) according to the instruction.

Verify this step by running `/!` in-game. You should see Incident's usage info.


## Performing a Capture

In order to perform encounter captures, the following macros will be needed
to properly segment the fights. They use features of the Incident addon.

> Capture Start

```
/! -all
/! +CHAT_MSG_MONSTER_EMOTE
/! +CHAT_MSG_MONSTER_YELL
/! +CHAT_MSG_RAID_BOSS_EMOTE
/! +CLEU
/! start
```

This macro clears any previously registered events, registers only boss-related
events, and finally starts the capture.

> Capture Stop

```
/! -all
/! stop
/console reloadui
```

This macro, similarly, clears any registered events, then stops the ongoing capture.
Finally, it performs an interface reload to save addon data to disk; read below for
why this is necessary.

Now, whenever you are about to attempt the boss of interest, you hit the
Capture Start macro, preferably a few seconds before the pull. Incident will
show a message that event capture has been started, among others.

After you kill or wipe the boss, make sure to hit the Capture Stop macro.
This way you stop the addon from recording new incoming events to the boss
segment. By stopping and starting the capture before the next attempt, multiple
boss attempts can be distinguished easily.


## Submitting Captures

When you are finished performing the sniffs, make sure to submit your data.

Incident stores all combat log dumps in a single file in the account directory,
under `WTF\Account\<name>\SavedVariables\!Incident.lua`. You might inspect the
file with a text editor before sending; it will contain strings of combat log
events. You might also list saved encounters with `/! list` in-game.

After the sniff has been submitted, you might remove Incident's data by running
`/! purge`. This will reduce memory usage after the next login. Alternatively,
you can delete the file from disk while the game client is not running; an empty
file will be recreated automatically on next login.


## Caveats

Incident, as any other addon, only writes data to disk when the player is either
logging out or reloading the interface. If you quit the game with Alt+F4 or the
game client crashes, the data captured since previous character login is lost.
