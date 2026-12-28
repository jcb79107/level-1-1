![Translucent red Nintendo 2DS showing a platform game and a stylus drawing.](assets/level-1-1-hero-translucent-red.png)

# Level 1-1

**Bring back the magic of your first Nintendo.**

Remember the jump you kept missing? Then you landed it and looked up. “Did you see that?”

Now it’s your kid calling you over. They beat a level, drew a monster, or recorded the voice it makes. Then they hand you the 2DS. “Here. You try.”

*Less scrolling. More imagination.*

Want to give your kid an original Nintendo 2DS, but the setup feels like a project? Pick the path that suits you. You can stop after any stage and still have something good to hand over.

| Path | Good fit if | Start here |
| --- | --- | --- |
| **Stock only** | You want games, photos, and sounds without changing the firmware. | [Stock checklist](QUICKSTART.md) |
| **Do it yourself** | You’re fine copying files to an SD card and following a written guide. | [Manual homebrew setup](HOMEBREW.md) |
| **Guided by AI** | You want one step at a time, with someone waiting while you check the screen. Use Muse on a computer, not a phone. | [Copy the Muse prompt](#start-a-guided-setup-with-muse) |

The goal is a 2DS your kid can use with Wi-Fi off: the games you picked, plus drawing and flipbook cartoons if you add homebrew.

## What’s tested

Level 1-1 is still a pilot. As of December 27, 2026, the firmware step has been done on an original 2DS, but the full setup has no recorded start-to-finish pass.

| Piece | Status |
| --- | --- |
| Stock checklist | **Not yet verified** by a recorded run on an original 2DS. |
| Custom firmware | **Tested on original 2DS.** The guide’s authors report it works on [every retail 3DS-family console](https://3ds.hacks.guide/key-information.html). |
| Junkdraw 0.5.2 | **Not yet verified** on an original 2DS. The steps were checked against the app’s source code. |
| DS and 3DS games on the SD card | **Not yet verified** on an original 2DS. The steps follow the tools’ official instructions. |
| HOME Menu themes | **Not yet verified** on an original 2DS. |
| Other 3DS-family models | **Not tested.** These instructions are for the original wedge-shaped 2DS. |

A row says “Tested on original 2DS” only after someone finishes that part on the real thing.

## Gear for a used 2DS

- **Padded zip case.** Buy one shaped for the original 2DS, ideally with a divider to keep the charger and cartridges away from the screens.
- **Two screen protectors.** Get an original 2DS set and check stylus response across the lower screen after fitting it.
- **USB-C charging adapter.** Pick an external adapter that lists 2DS support and use the power supply its maker specifies. Keep the Nintendo charger for testing. [Hyperkin charging kit](https://wholesale.hyperkin.com/products/shockline-type-c-usb-power-supply-for-3ds-2ds-dsi-10w-5v) · [Nintendo charger](https://www.nintendo.com/us/store/products/ac-adapter-nintendo-2ds-nintendo-3ds-xl-nintendo-3ds-nintendo-dsi-xl-and-nintendo-dsi-82577/)
- **Spare stylus.** Get one that fits the original 2DS slot.
- **Circle Pad replacement, if needed.** Test every direction and check that the stick returns to center. Replace a worn or missing cap. For drift, calibrate first. Persistent drift or dead directions may call for a compatible joystick module. [iFixit original 2DS repair reference](https://www.ifixit.com/Device/Nintendo_2DS)

While you can still return it, check charging, battery life, the touchscreen, shoulder buttons, sleep switch, and cartridge slot.

## Set it up in three stages

### Stage 1: Ready to play

Follow the [stock 2DS checklist](QUICKSTART.md). Test the console, play a cartridge, and try Nintendo 3DS Camera, Nintendo 3DS Sound, and Mii Maker. Review parental controls, then hand it over with Wi-Fi off. No custom firmware needed. [Nintendo 2DS manual](https://csassets.nintendo.com/noaext/image/private/t_KA_PDF/manual-nintendo-2ds-operations-english)

Pick a few compatible DS or 3DS games you own or lawfully acquired. Use personal backups only where permitted. Level 1-1 links to authorized homebrew releases and excludes commercial game downloads, BIOS files, title keys, and piracy sources.

### Stage 2: Ready to create

Optional. This stage changes the console’s firmware, which carries a small risk of leaving it unusable. Use the [manual setup](HOMEBREW.md) or the [Muse prompt](#start-a-guided-setup-with-muse) to add Junkdraw, then draw a bouncing ball, save it, and reopen it offline.

### Stage 3: Make it theirs

Put their favorites where they can find them and pick a stock color. If you finished Stage 2, you can [copy DS and 3DS cartridges you own to the SD card](GAMES.md) and add a [custom theme](#premade-home-menu-themes). Then run [The First Handoff](QUICKSTART.md#the-first-handoff).

## Start a guided setup with Muse

**Use Muse on a computer, not your phone.** You’ll download files and copy them to the 2DS’s SD card, so you need a computer with an SD card slot or a USB card reader.

On that computer, open [muse.ai](https://muse.ai) and paste in this prompt. Muse has web access, so it can follow the live 3DS Hacks Guide with you. You handle the buttons and the SD card.

Tested with Muse, though a full run through the Junkdraw test hasn’t been recorded yet. Other AI chats may decline the firmware steps. If Muse isn’t available, the [manual setup](HOMEBREW.md) covers the same ground.

```text
Guide me through setting up Junkdraw on an original wedge-shaped Nintendo 2DS.
I’ll handle the console and all SD card changes. I should be using you on a
computer, not a phone, because I need to copy files to the SD card.

RULES FOR THE WHOLE SETUP
- Give one action at a time, with the guide link, what I should see, and a
  question to confirm it. Wait for my reply.
- Open the live guide page before each firmware step. Never assume a step is
  still current, and never fill in steps from memory. If you can’t read the page,
  ask me to open it and paste the relevant step.
- If a screen differs or shows an error, stop. Don’t guess. Ask me for the exact
  text, then use https://3ds.hacks.guide/troubleshooting.html
  If that doesn’t cover it, send me to the help link on that page.
- Never suggest formatting, deleting, resetting, or uninstalling as a
  troubleshooting shortcut. If the live guide itself requires one of these, show
  me the step, say exactly what will be lost, and check that I have a backup.
- Label each change as an SD card file change (usually easy to undo) or a
  firmware change (harder to undo, with a small risk to the console).
- Before any firmware change, or anything that overwrites or erases data, say
  what it does and how to undo it. Go ahead only after I reply “yes” to that step.
- Keep a progress note: stage, model, system version, firmware state, backup
  location, last confirmed step with its link, and next step. Leave out serial
  numbers. Show it after each section and whenever I pause. If I paste one back,
  check my current screen before continuing.

1. CHECK WHAT I HAVE
Ask if I’m on a computer with an SD card slot or USB card reader. If I’m on a
phone, ask me to switch to a computer and paste this prompt there before we start.
Ask if I’m pasting a progress note, then if I have the console in hand. If it
hasn’t arrived, give me a short gear checklist and stop there. If I have another
model, pause and point me to the guide for that model. Ask if the stock console
charges, plays a cartridge, and responds to touch. Fix problems there first.
Ask for my full System Settings version (including region suffix), current screen,
and existing custom firmware state. If that state is unclear, use
https://3ds.hacks.guide/checking-for-cfw.html before picking a route.

2. FIRMWARE
Confirm the console is charged and I’ve copied the full SD card to my computer
before any file or firmware changes. Use https://3ds.hacks.guide/ and match the
live guide to my model, version, region, and firmware state. Continue through the
end of its Finalizing Setup page, including copying the backups it creates to my
computer. Confirm Homebrew Launcher opens.

3. JUNKDRAW
Have me download 3ds_junkdraw.3dsx from
https://github.com/randomouscrap98/3ds_junkdraw/releases/tag/0.5.2 on my computer.
With the 2DS powered off, copy it to /3ds/3ds_junkdraw.3dsx on the SD card.
Safely eject and reinsert the card, turn the console on, set Wireless
Communication to Off in HOME Menu Settings, and launch Junkdraw.

Guide me through drawing a ball with the stylus, then tapping Up while holding R
to make a second and third page with the ball at different heights. Press Start,
choose Session Options, then Page Loop Last Pg, and exit the menu. Hold R and Up
to flip through the pages in a loop. Junkdraw has no play button.
Have me save as Ball test, close the app, power off and on, confirm wireless is
still off, then load the save. Check all three drawings, set Page Loop Last Pg
again (it isn’t saved with the drawing), and flip through them once more.

4. MY OWN GAMES (OPTIONAL)
After the Junkdraw test, ask if I want to copy DS or 3DS cartridges I own to the
SD card. Only help with cartridges I have in hand. Don’t find or link to game
downloads. Check free space first, and offer to back up cartridge saves with
Checkpoint. Follow these live pages one step at a time:
- Copy a DS cartridge or install a 3DS one:
  https://3ds.hacks.guide/dumping-titles-and-game-cartridges.html
- Install TWiLight Menu++ to play DS copies:
  https://wiki.ds-homebrew.com/twilightmenu/installing-3ds
- Add HOME Menu icons for DS games:
  https://wiki.ds-homebrew.com/ds-index/forwarders
Have me check that each game launches, saves, and reopens with wireless off.

5. THEME (OPTIONAL)
After I confirm the Junkdraw test passed, ask if we want a HOME Menu theme.
Let my kid pick a favorite, like Mario, Yoshi, or Kirby, from two options I’ve
previewed. If we already have a theme, use HOME Menu Settings → Change Theme.
For a custom theme, use a compatible theme ZIP I’m allowed to use. With the 2DS
off, place the ZIP in /themes/ on the SD card, then use Anemone3DS to preview and
install it as a single theme. Follow the controls for my installed version and
check https://github.com/astronautlevel2/Anemone3DS/wiki/Usage if needed.
If themes are unavailable or we want to skip, move on.
Restart with wireless off and confirm the theme sticks and Junkdraw still opens.
To undo it, pick a stock theme in HOME Menu Settings → Change Theme.

6. THE FIRST HANDOFF
Have me confirm each of these, one at a time: wireless is off after a restart;
parental controls are reviewed; each game we picked launches; Junkdraw opens and
Ball test reloads; my kid can get back to their favorite activities; and I know
how to undo the theme, copied games, Junkdraw, and firmware changes. For firmware
removal, point me to https://3ds.hacks.guide/uninstall-cfw.html and explain its
warnings, but don’t start it. Finish with what I confirmed, what I skipped, and my progress note.
```

## Premade HOME Menu themes

After Junkdraw passes, preview a few of these community-made themes on your computer and let your kid pick a favorite.

- **Mario** · [Pixel Mario Theme](https://themeplaza.art/item/105131)
- **Yoshi** · [Yoshi’s Island – Aboveground (Alt)](https://themeplaza.art/item/109580)
- **Kirby** · [Kirby & Bandana Dee](https://themeplaza.art/item/112582)
- **Pikachu** · [Cosplay Pikachu](https://themeplaza.art/item/134520)
- **Animal Crossing** · [Animal Crossing Panorama](https://themeplaza.art/item/3220)

Download the theme ZIP on your computer, then follow the [theme steps](HOMEBREW.md#optional-pick-a-home-menu-theme). If the theme is unavailable, try another or stick with a stock color.

## What’s planned

1. **Test the basics on an original 2DS.** Run the stock checklist and The First Handoff.
2. **Pilot Junkdraw on an original 2DS.** Pass the [quick test](HOMEBREW.md#quick-test-on-an-original-2ds) offline and check that the [optional theme](HOMEBREW.md#optional-pick-a-home-menu-theme) sticks after a restart.
3. **Test copied games on an original 2DS.** Run [one DS and one 3DS cartridge](GAMES.md) through install, save, and reopen offline.
4. **Pilot setup with parents.** Try all three paths. Publish v1 after families can repeat setup and open games and saved creations offline.
5. **Add creative apps slowly.** Each one has to meet the [offline-first checklist](HOMEBREW.md#what-an-app-needs-to-make-the-list).

Inspired by [WiiReady](https://github.com/jcb79107/wiiready). Level 1-1 is an independent project. Nintendo, Nintendo 2DS, and Mii are Nintendo marks.
