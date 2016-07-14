This is a small application for **OS X** to automate the fiddly process of playing Sid Meier's Alpha Centauri _over email_.
Instead of emailing save-files back and forth, a cloud directory is shared between the players, and the application manages the files and prompts players when it is their turn.

## Getting the game to run beautifully
1. Buy and install [Sid Meier's Alpha Centauri™ Planetary Pack](https://www.gog.com/game/sid_meiers_alpha_centauri).
2. Configure the Wine environment  
Run the Wineskin application `/Applications/Sid Meier's Alpha Centauri.app/Contents/Resources/game/Alpha Centauri Alien Crossfire.app/Wineskin.app`.  
Go to the _Advanced_ pane and set the _Windows EXE_ field to `/Program Files/GOG Games/Sid Meier's Alpha Centauri/terranx.exe`. The go to the [Set Screen Options] pane and set the following:
    * Override Settings: Rootless (windowed), Normal Windows
    * Installer Options: Force normal windows
    * Override Wine control of Screen Settings: Override
3. Configure the game  
Replace the text in `Library/Application Support/GOG.com/Sid Meier's Alpha Centauri/Alpha Centauri.Ini` with the following text. This will make the game scale to the screen resolution, get the loading time down to a second, and importantly act properly as a fullscreen window.

```
    [PREFERENCES]
    ForceOldVoxelAlgorithm=1
    [Alpha Centauri]
    DirectDraw=0
    ds3d=1
    eax=1

    FastUnitAnim=0
    SmoothUnitAnim=0
    MainFontSize=16
    InterludeFontSize=16
    DisableOpeningMovie=1
    Prefs Format=12
    Difficulty=0
    Map Type=0
    Top Menu=4
    Faction=1
    Preferences=10111011111000011001111110000111
    More Preferences=101110100111000101101001
    Semaphore=00000000
    Announce=111100001010101001
    Rules=1101000001110
    Customize=0
    Custom World=2, 1, 1, 1, 1, 1, 1,
    Time Controls=1
    WindowsFileBox=0
    Main Volume=127
    Voice Volume=85
    Music Volume=63
    SFX Volume=95
    DontResetBeginnerPrefs=0
```
## Setting up a game
...
