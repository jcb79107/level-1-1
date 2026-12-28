# Optional drawing and animation

Add one app to the original wedge-shaped Nintendo 2DS. [Junkdraw](https://github.com/randomouscrap98/3ds_junkdraw/tree/0.5.2) is an MIT-licensed stylus drawing app with flipbook-style pages.

**Status: not yet verified on an original 2DS.** These steps were checked against Junkdraw’s source code, but nobody has recorded a hands-on pass. Its developer also says 0.5.2 [“might be unstable for a while”](https://github.com/randomouscrap98/3ds_junkdraw/releases/tag/0.5.2) after a rewrite, so save often.

Want Muse to guide you one step at a time? Use the [guided setup prompt](README.md#start-a-guided-setup-with-muse) on a computer, not a phone.

## Set up Homebrew Launcher

This part changes the console’s firmware. The guide’s authors describe a [remote but real chance](https://3ds.hacks.guide/key-information.html) of leaving it unusable, so follow every step. Prefer to skip it? The [stock setup](QUICKSTART.md) stands on its own.

1. Charge the console. On a computer with internet access and an SD card reader, copy the full SD card to a backup folder before changing files.
2. Start at the live 3DS Hacks Guide. Use its existing firmware check for a secondhand console, then follow the branch for your model, region, system version, and firmware state. Continue through the end of [Finalizing Setup](https://3ds.hacks.guide/finalizing-setup.html), copy the backups it creates to your computer, and check that Homebrew Launcher opens. If the console shows something unexpected, stop and use the guide’s troubleshooting. Don’t format or delete anything to get past an error. [3DS Hacks Guide](https://3ds.hacks.guide/) · [Checking for custom firmware](https://3ds.hacks.guide/checking-for-cfw.html)

## Add Junkdraw

1. On your computer, download `3ds_junkdraw.3dsx` from the release assets. [Junkdraw 0.5.2](https://github.com/randomouscrap98/3ds_junkdraw/releases/tag/0.5.2)
2. Turn the 2DS all the way off before taking out the SD card. Copy the file into the top-level `3ds` folder so the path is `/3ds/3ds_junkdraw.3dsx`. Create the folder if it’s missing. Safely eject the card and put it back in the console.
3. Turn wireless off in **HOME Menu Settings → Wireless Communication**. Open **Homebrew Launcher** and choose **Junkdraw**. If it’s missing, check the file name and path on your computer. If it won’t run, stick with the [stock setup](QUICKSTART.md) and use the upstream project for app troubleshooting.

## Quick test on an original 2DS

Use Junkdraw 0.5.2 and a new test project. After copying the app to the SD card, keep **Wireless Communication** off for every check.

- [ ] **Install and launch.** Junkdraw appears in Homebrew Launcher and opens to a drawing canvas.
- [ ] **Draw.** Draw a ball with the stylus. Erase part of it and redraw it. The strokes and eraser respond where you touch.
- [ ] **Animate.** Hold **R** and tap **Up** to move to a new page. Draw the ball higher, then repeat for a third page. Press **Start**, choose **Session Options → Page Loop Last Pg**, and exit the menu. Hold **R** and **Up**. The three drawings flip past in order and loop. Junkdraw has no play button.
- [ ] **Save and reopen offline.** Press **Start → Save**, name it `Ball test`, close the app, and power the 2DS off and back on. Confirm wireless is still off. Relaunch Junkdraw, load `Ball test`, and check that all three drawings are intact. Set **Page Loop Last Pg** again, since it isn’t saved with the drawing, and flip through them.

Pass when all four boxes are checked. If one fails, note the step, your Junkdraw and Luma3DS versions, and what appeared on screen.

## Optional: Add games you own

[Copy your DS and 3DS cartridges to the SD card](GAMES.md) so your kid can switch games without swapping cards.

## Optional: Pick a HOME Menu theme

After Junkdraw passes, preview two themes and let your kid pick. “Mario or Yoshi?” is plenty. A bright stock color works too.

1. **Use a theme you already have.** Open **HOME Menu Settings → Change Theme** and pick it. [Nintendo’s theme instructions](https://en-americas-support.nintendo.com/app/answers/detail/a_id/12420/p/172)
2. **Or use a custom theme.** If Anemone3DS is available from your [homebrew setup](https://3ds.hacks.guide/finalizing-setup.html), copy a compatible theme ZIP you’re allowed to use, without unzipping it, to `/themes/` on the SD card with the console powered off. Safely eject and reinsert the card. Open Anemone3DS, preview the theme, and use its normal single-theme install. [Anemone3DS instructions](https://github.com/astronautlevel2/Anemone3DS/wiki/Usage)
3. **Check it.** Restart with wireless off. Confirm the theme is still there and Junkdraw opens. To go back, choose a stock theme under **Change Theme**. If the theme menu or your chosen theme is unavailable, skip this step.

When you’re done, run [The First Handoff](QUICKSTART.md#the-first-handoff).

## Undo the optional changes

- **Theme.** Choose a stock theme in **HOME Menu Settings → Change Theme**.
- **Junkdraw.** Power off the console and delete only `/3ds/3ds_junkdraw.3dsx` from the SD card. Drawings live in `/3ds/junkdraw/saves/`. Copy that folder to your computer if you want to keep them.
- **Copied games.** Follow [Remove a game](GAMES.md#remove-a-game), and back up saves first.
- **Custom firmware.** Removing it is riskier than leaving it alone, and it can make the console unusable in some cases. Don’t use it to fix a problem. If you still want to go back to stock, read every warning in the guide first. [Uninstall CFW](https://3ds.hacks.guide/uninstall-cfw.html)

## What an app needs to make the list

Every app Level 1-1 recommends has to work with Wi-Fi off. Here’s where Junkdraw 0.5.2 stands.

| Requirement | Why it matters | Junkdraw 0.5.2 |
| --- | --- | --- |
| Launches offline | Works in the car, no network needed | Needs the quick test |
| Saves on the device | Your kid’s work stays with them | Yes, in the source code |
| Reopens saved work offline | Creations are still there tomorrow | Needs the quick test |
| No account | Nothing to sign up for | None found in the source code |
| No ads | Nothing competes with the drawing | None found in the source code |
| No surprise connections | You decide when it goes online | Uses the network only if you choose **Download Export** or **Receive References** |
