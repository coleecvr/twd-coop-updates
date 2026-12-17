# TWD: Saints & Sinners Co-op

A co-op mod for *The Walking Dead: Saints & Sinners* (Chapter 1, Steam version). Two players, one campaign, played together over Steam.

Started as a little project to play through the game with a buddy, and it's grown from there. It's still early, so there are bugs. We play it, find stuff that breaks, fix it, and push an update. Back up your saves (the installer does this for you, but still).

## How to install

1. Grab the latest zip from [Releases](https://github.com/coleecvr/twd-coop-updates/releases).
2. Unzip it somewhere it can stay.
3. Close the game, then run `Install TWD Co-op.cmd`.
4. Open `TWD Co-op.exe`. One of you hosts, the other joins with a 6-digit code.

Windows might warn you about the files since they're not signed by a big company. Click "More info" then "Run anyway".

## Updates

You only install it by hand once. After that the co-op window checks here for new versions and shows an **Update Available!** button with the patch notes. Click it and it handles the rest. Every release is signed, so the window won't install anything that didn't come from me.

Patch notes for every version are on the Releases page.

## How it connects

Everything goes through Steam's relay servers. No port forwarding, no VPN, and nobody connects to your PC directly. The host has to accept anyone who tries to join.

## Found a bug?

Open an issue here, or let me know however you found this. If your game crashed, the co-op window has a "Make a problem report" button. It makes a zip you can send along (nothing gets sent on its own).

## Credits

Built from scratch, but definitely not without help from other people's work:

- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS): the mod loader that makes all of this possible
- [substatica's TWD-CH1-SDK](https://github.com/substatica/TWD-CH1-SDK): a huge help for figuring out where things are in the game
- [coop-anything](https://github.com/cranebeaker/coop-anything): good notes on UE4SS crashes and running two copies of a game
- [ue4ss-bridge](https://github.com/littleRabbit94/ue4ss-bridge) and the [X4 named-pipes notes](https://github.com/bvbohnen/x4-projects): examples of talking to a program outside the game
- [elliotttate's UE4SS guide](https://gist.github.com/elliotttate/f10daaa59bd9cdc7f608ccd7a1767b2d)
- Everyone in the game's Steam discussions who posted fixes for headsets, controls and height
- The co-op window uses Python, Tcl/Tk and OpenSSL, packed with PyInstaller. Their licenses are in `THIRD_PARTY.txt` in every zip.

Not affiliated with Skydance Interactive, AMC or Skybound. You need your own copy of the game.
