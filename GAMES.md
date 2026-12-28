# Optional: Put your own games on the SD card

Copy the cartridges you own onto the 2DS, so your kid can switch games without carrying (or losing) the tiny cards. Cartridges work fine without any of this.

**Status: not yet verified on an original 2DS.** These steps follow the current GodMode9 and TWiLight Menu++ instructions, but Level 1-1 hasn’t recorded a hands-on pass.

**Use games you own, and only where personal copies are permitted.** Level 1-1 doesn’t link to game downloads. If you sell or give away a cartridge, delete your copy.

## Before you start

- [ ] Finish the [homebrew setup](HOMEBREW.md) through the guide’s Finalizing Setup page. That installs GodMode9, FBI, and Checkpoint, which you’ll use here.
- [ ] Charge the console and copy the full SD card to your computer.
- [ ] Check the free space on the SD card. DS games are up to 512 MB each. 3DS games can be up to 4 GB each. Leave some room, because installs can fail when the card is full.

## DS games

DS games can’t be installed like 3DS games. They stay on the SD card as `.nds` files and open in TWiLight Menu++, a free launcher.

### 1. Install TWiLight Menu++

1. On your computer, download `TWiLightMenu-3DS.7z` from the [latest release](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest) and extract it.
2. Power off the 2DS and put its SD card in your computer. Copy `_nds`, `BOOT.NDS`, `roms`, and `TWiLight Menu.cia` to the top level of the card. If your computer asks about folders that already exist, merge them. Don’t replace them.
3. Safely eject the card, put it back, and turn on the 2DS. Open **FBI**, go to **SD**, select `TWiLight Menu.cia`, and install it.

[Official install instructions](https://wiki.ds-homebrew.com/twilightmenu/installing-3ds)

### 2. Copy a DS cartridge

1. Power off the 2DS and insert the cartridge. Hold **Start** while turning it on to open GodMode9.
2. Open **[C:] GAMECART** and select the file ending in `.nds`. Skip the trimmed version, which can cause problems.
3. Choose **Copy to 0:/gm9/out**. If GodMode9 asks to unlock or write to anything other than the SD card, press **B** and check the guide.
4. Power off and put the SD card in your computer. Move the file from `/gm9/out/` to `/roms/nds/`, creating the folder if it’s missing. Give it a name your kid will recognize and keep `.nds` at the end.
5. Put the card back, open **TWiLight Menu++**, and launch the game. Save, power off, and check that the save is still there.

[Official cartridge instructions](https://3ds.hacks.guide/dumping-titles-and-game-cartridges.html)

### 3. Optional: Give it a HOME Menu icon

A forwarder is a shortcut that opens one DS game straight from the HOME Menu. Turn Wi-Fi on for the downloads, then turn it off again.

1. In **Universal-Updater**, install **NDSForwarder** and the **nds-bootstrap forwarder pack**.
2. Open **Homebrew Launcher → NDS Forwarder Generator**, pick the game, and confirm.
3. Launch it from the HOME Menu with Wi-Fi off. Leave the `.nds` file where it is, since the shortcut points to it.

[Official forwarder instructions](https://wiki.ds-homebrew.com/ds-index/forwarders)

## 3DS games

GodMode9 can install a 3DS cartridge straight to the HOME Menu.

1. Power off, insert the cartridge, and hold **Start** while turning the 2DS on.
2. Open **[C:] GAMECART** and select the file ending in `.trim.3ds`. Choose **NCSD image options → Install game image**.
3. GodMode9 asks to unlock **SysNAND (lvl1)** writing and shows a button combination. That request is expected here. If it asks for a different level, press **B** and stop.
4. When it finishes, power off, remove the cartridge, and turn the 2DS on. Launch the game from the HOME Menu with Wi-Fi off.

If the direct install doesn’t work, use the guide’s [.CIA steps](https://3ds.hacks.guide/dumping-titles-and-game-cartridges.html), then install the file with FBI.

## Keep saved games

A copied game starts fresh. It doesn’t bring over the save on the cartridge. Use **Checkpoint** to back up the cartridge’s save before you start, and copy the `/3ds/Checkpoint/` folder to your computer.

## If a DS game won’t run

Update TWiLight Menu++, set that game’s settings back to default, and check the [nds-bootstrap help page](https://wiki.ds-homebrew.com/nds-bootstrap/faq). Some games have known problems, so keep the cartridge handy. Don’t format the SD card to fix one game.

## Remove a game

- **DS game.** Delete its `.nds` file. Its save sits in a `saves` folder nearby, so copy that first if you want it. Remove a HOME Menu shortcut in **FBI → Titles**.
- **3DS game.** Back up its save with Checkpoint, then delete it in **System Settings → Data Management → Nintendo 3DS → Software**. Deleting the game can delete its save.
- **TWiLight Menu++.** Follow the [official uninstall steps](https://wiki.ds-homebrew.com/twilightmenu/uninstalling-3ds), and back up any `saves` folder first.
