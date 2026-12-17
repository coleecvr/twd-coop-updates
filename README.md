# TWD Saints & Sinners co-op: updates

Downloads for an unofficial, fan-made mod that lets two people play the campaign of *The Walking Dead: Saints & Sinners* (Steam version, Chapter 1) together.

**This is an early test version.** A few friends play and test it. Expect bugs, and keep backups of your saves.

## Getting it
- **First time:** download the zip from **Releases**, unpack it, close the game and double-click `Install TWD Co-op.cmd`. Then play with `TWD Co-op.exe`.
- **After that:** the co-op window checks this page by itself and shows an **Update Available!** button, with the patch notes. One click downloads and installs it.
- Every release is signed. The co-op window installs nothing whose signature does not match.

## Patch notes
Every release on the **Releases** page lists what changed, in short, plus anything we'd like players to try in the game. The same notes show in the co-op window when it updates. The full history is in `CHANGES.md` inside each zip.

## Thanks and credits
This mod was written from scratch, but it stands on other people's public work:
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT licence): the mod loader that runs everything, and its documentation.
- [substatica's TWD-CH1-SDK](https://github.com/substatica/TWD-CH1-SDK): the community SDK whose class and function names showed us where to look in the game.
- [The coop-anything playbook](https://github.com/cranebeaker/coop-anything): its notes on UE4SS crashes and on giving each game copy its own role saved us time.
- [ue4ss-bridge](https://github.com/littleRabbit94/ue4ss-bridge) and the [X4 named-pipes notes](https://github.com/bvbohnen/x4-projects): examples of talking to a program outside the game.
- [elliotttate's UE4SS modding guide](https://gist.github.com/elliotttate/f10daaa59bd9cdc7f608ccd7a1767b2d): how game structures look from Lua.
- The players in the game's Steam discussions who wrote down fixes for height, headsets and controls.
- The co-op window is packed with PyInstaller and contains Python (PSF licence), Tcl/Tk and OpenSSL. Their licence notices are in `THIRD_PARTY.txt` in every zip.

Not affiliated with or endorsed by Skydance Interactive, AMC or Skybound. You need your own copy of the game.
