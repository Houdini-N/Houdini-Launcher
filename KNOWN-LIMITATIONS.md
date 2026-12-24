# Known problems and limits (0.5.0 Alpha)

- **Alpha software.** Settings and data formats may change between versions.
- **Not signed.** Windows SmartScreen may warn: compare the checksum, then More info > Run anyway.
- **Community** holds at most 100 accounts, 20 members in a group and 20 messages a minute. Messages
  are not end-to-end encrypted.
- **Encrypted calls** are protected on the way and from the voice server, but not from whoever runs the service: the key
  comes from our database. The encryption has not been reviewed by anybody outside the project.
- **IP addresses:** Houdini does not send yours to other users. Games, game servers and other programs can show it, and
  Houdini cannot prevent that.
- **Voice and sharing** go through one server of ours. It takes at most 20 people in a lounge and 60 in calls at the
  same time, and a few shared screens. Voice goes before sharing: when the server is near its limit, new sharing is
  refused. If the month's traffic is used up, voice is off until there is room again; everything else goes on.
- **Both need 0.5.0.** Somebody with 0.4.0 can chat as before, but sees no lounges and cannot be called.
- **Who talks, and whose microphone is on,** is shown for the lounge you are in. Of other lounges you see who is
  there, how many, who shares, and who a moderator has silenced.
- **1080p at 60 pictures a second** is a goal, not a promise: it depends on both PCs and connections. The shared
  picture has been tried with AMD graphics only.
- **Windows' own window for choosing what to share** is in Windows' language and look.
- **Notices above a game** cannot be shown in exclusive full screen. There you only hear them.
- **Joining a friend's session** opens Steam lobby links and Roblox server links that somebody pastes.
  It is tested with made-up links, not yet with two people in a real game. Houdini cannot see how many
  places a game's lobby has.
- **Finding games** has been tried with real installed games from Steam and the Xbox app. Battle.net, Riot and Epic are
  tried with made-up installations; EA and Rockstar only with made-up records. Ubisoft, GOG, Amazon, and Roblox and
  Minecraft from their own web pages have not been tried with a real game. If something is missing, use
  **Find games > Add folder** and tell us.
- **World of Warcraft** is now started through Battle.net. That is tried with a stand-in for Battle.net, not yet with
  the real game. If it still says BLZ51914400, please report it.
- **Roblox badges** are not part of this version: Roblox does not let apps ask for a user's API key.
- **Windows 10, NVIDIA and Intel graphics** are not tested yet.
- **Windows games only.** Programs made for a console are named as such and not started.
- **Graphics settings** are offered only for games whose own settings file the launcher knows.
- **Achievements:** Steam's are read from the files Steam keeps on this PC, after you allow it. Valve does not document
  those files, so a Steam update can stop it until the launcher is changed; your own Steam Web API
  key is the documented way and still works. Icons and rarity are fetched only when you turn that
  on. Minecraft draws banners, heads, beds, chests, shields and
  pots as models, without a flat picture, so those show none. Games without a real
  achievement source show only Houdini's own achievements.
- **Benchmarks and the overlay's frame rate** read Windows event tracing and need administrator
  rights or membership of the Performance Log Users group.
- **The FPS overlay** is a window of its own above the game. It shows in borderless and windowed
  games; Windows draws nothing above a game in exclusive full screen. A game started outside the
  launcher can take up to 15 seconds to be recognised.
- **Processor core temperature and motherboard fans** need a driver in the Windows kernel, which is
  not installed. Processor power comes from Windows' own energy meter, where the processor has one.
- **OptiScaler has not been tried in a real game yet.** Turning it on and putting a game's files back
  is tested with stand-in files only. A test needs an installed single-player game without anti-cheat
  that has DLSS, FSR 2 or later, or XeSS of its own.
- **Upscalers:** FSR is included; DLSS and XeSS need the makers' own files and are not verified on
  NVIDIA and Intel cards.
