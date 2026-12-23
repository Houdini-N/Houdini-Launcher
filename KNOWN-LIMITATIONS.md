# Known problems and limits (0.4.0 Alpha)

- **Alpha software.** Settings and data formats may change between versions.
- **Not signed.** Windows SmartScreen may warn: compare the checksum, then More info > Run anyway.
- **Community** holds at most 100 accounts, 20 members in a group and 20 messages a minute. Messages
  are not end-to-end encrypted. There are no voice calls yet.
- **Joining a friend's session** opens Steam lobby links and Roblox server links that somebody pastes.
  It is tested with made-up links, not yet with two people in a real game. Houdini cannot see how many
  places a game's lobby has.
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
