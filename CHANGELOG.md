# Version history

[Svenska](CHANGELOG.sv.md) · [العربية](CHANGELOG.ar.md)

Newest first. Each version's files are under [Releases](../../releases).

## 0.6.0 Alpha, 26 December 2026

**You are asked to read and accept the terms again.** The privacy policy has new text about reports. The rest is unchanged.

**New**
- **Report a problem** is under Settings, on a game's page, and shown when a game has crashed. If Houdini itself crashed, it asks once the next time it starts.
- **You see the whole text first.** Nothing is sent by itself. Houdini takes out names, folder paths, addresses and keys, but does not recognise everything, so read the text before you send it. Each part can be left out.
- **Without an account or a connection** you can copy or save the report. If you are signed in to Community but offline, it waits on your PC and is sent once only.
- **My tickets** shows number, status and answers. There you can answer, say whether it helped, or delete the ticket.
- **A notice** comes when you get an answer, also if Houdini was closed at the time.

**Good to know:** a ticket that waits for your answer closes after 30 days. The technical part is deleted 30 days after the ticket was closed, and at the latest 90 days after the last thing that happened in it.

**Known fault:** backups do not work for games from the Xbox app yet. If **Back up before every launch** is on for such a game, Houdini does not start it. Turn that off and the game starts.

**Not tried yet:** reports have been tried in the real service with one account, from sending to answer, closing and deleting. Opening a ticket again, closing and deleting by itself, and two separate accounts are so far only tried in a test environment. NVIDIA, Intel and Windows 10 are not tried. The rest is in [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md).

## 0.5.2 Alpha, 25 December 2026

**Everybody should update.** 0.5.1 and earlier could change a game's saves and files while the game was running, if it was started outside Houdini, for example from Steam. That could cost progress. It only happened when you pressed Restore, or changed a graphics add-on, during play. 0.5.2 refuses.

**Fixed**
- **Saves are never restored while the game runs,** also when you started it from Steam, another store or by hand.
- **The same goes for graphics add-ons and a game's own graphics settings.** If Houdini cannot tell whether the game is closed, nothing is changed.
- More than a hundred texts that were only in English, most of them messages about faults, are now in Swedish and Arabic too.

**New**
- **Close game,** beside Play, while the game runs. The game is asked to close and is never forced. Save in the game first.
- **Why Restore waits** is said while the game runs, and what “Before a restore” means: restore that copy to undo.

**Known fault:** backups do not work for games from the Xbox app yet. The rest is in [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md).

**Find your backups:** open the game in the Library and choose **Backups**. Choose the save folder under **Profile** first. Your earlier backups are still there.

## 0.5.1 Alpha, 25 December 2026

Faults you reported in 0.5.0, and what you asked for around voice and sharing.

**Fixed**
- **World of Warcraft: Forever** is known by its right name and cover, and is started by Battle.net itself. Other Battle.net games that 0.5.0 did not know are found too, such as Cyberpunk 2077 and The Witcher 3.
- **Play time** counts the game, not a helper that opens before it.
- **Notices when the window is closed.** Houdini asks once whether it may stay beside the clock and start with Windows. What came while it was closed is told when it starts.
- **Blurred sharing.** On a weak connection the picture gets smaller instead of blurred, and large again when it stands still.
- **21, 24 or 32 pictures a second** while sharing a game. At most 60 are sent.
- **Pictures:** a slow upload is not cut off after 15 seconds, more files are accepted, and what went wrong is said where you see it.
- The figures count each shared picture by itself, not together with cameras.

**New**
- **Games you start outside Houdini** are recognised and added to the library. Turn it off in Settings if you like.
- **Up to three people share at the same time.** See them beside each other or make one large.
- **See your own shared picture**, or hide it while the sharing goes on.
- **Movement or Sharp text:** choose what matters most in what you share.
- **Invite friends to a Live Lounge** with a right click. They choose Join or Decline.
- **Show my game activity to friends** is on for new members, and is said when you make your profile. If you already have an account, your choice stays.

**If you come from 0.5.0:** the privacy policy says more about game activity, so you are asked to accept the terms again. Friends with 0.5.0 can still chat, talk and share with you. 0.5.0 stays under Releases if you need to go back.

**Not verified yet, and known problems:** [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md)

## 0.5.0 Alpha, 24 December 2026

Voice, sharing, and what you told us about 0.4.0.

**New**
- Call a friend, with or without camera. Groups have **Live Lounges**, voice channels you walk in and out of.
- Share a window or a whole screen with its sound. Watch it larger, in a window of its own or in a small one on top.
- Push to talk, noise reduction, and a volume for each person that only you hear.
- **Find games**: one search through every store, your drives and folders you choose. It says what each store answered.
- Riot Games, the EA app, Rockstar Games, and Roblox and Minecraft from their own web pages.
- Your own picture as profile picture, banner and chat background, with a preview where you choose what is seen.
- Notices above the game while you play, and a button to try one.

**Fixed**
- Games that were not found: Battle.net games, and all games in Epic's new launcher.
- World of Warcraft and other Battle.net games are started through Battle.net, which signs you in.
- Stores' own programs, such as RiotClientServices, are no longer taken for games.
- Games without a picture show their own name and icon.
- An invitation to a game you do not have says so, and opens its store page.
- The launcher asks once whether friends may see what you play. It stays off until you say yes.
- Moving pictures play smoothly.
- Texts that were cut off in narrow windows.

**If you come from 0.4.0:** the privacy policy has a new part about voice, camera and sharing, so you are asked to accept the terms again. Friends with 0.4.0 can still chat with you, but not call. 0.4.0 stays under Releases if you need to go back.

**Not verified yet, and known problems:** [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md)

## 0.4.0 Alpha, 24 December 2026

The first public version.

**New**
- Community: friends, private chat, groups with text channels, stickers, pictures, reactions and game invitations.
- One library for Steam, Epic, GOG, Xbox, Ubisoft Connect, Battle.net, Amazon Games and games you add yourself.
- Live monitor, benchmarks with real frame times, save backups and AMD FSR in a test scene.
- Houdini's own achievements, and real ones from Steam and Minecraft: Java Edition.
- English, Swedish and Arabic; light, dark and AMOLED themes.
- Signed updates that you ask for yourself.
- A link to our Discord in the side menu.

**Known problems:** [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md)
