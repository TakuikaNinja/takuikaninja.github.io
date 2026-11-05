---
title: "ASCII Turbo File: Memory Cards before Memory Cards"
date: 2026-11-05 20:18:21 +1300
tags: Famicom SFC SNES GB GBA ASCII TurboFile
---

Move over, N64 & PS1. ASCII has your shared game saves covered.

## Game Saves in the 80's

We probably take automatic game saves and emulator savestates for granted these days, so it's quite easy to forget what it used to be like. Unless you wanted to leave the game running and risk losing progress after a power outage, you had to rely on the game providing some method to save and load that data. Passwords are ubiquitous with this era of gaming for a reason - it could be programmed into the game without any additional hardware required, since they were essentially using *you* as the storage medium. There are other save methods including cassette tapes and floppy disks but those aren't relevant for this topic.

Battery-backed saves have been documented extensively online, so I'll skip the explanation for brevity. One downside is that much like ROM and mapper chips, the cost of including a RAM chip and battery on every cartridge adds up fairly quickly. What if that cost could be offloaded onto a separate device that could be shared and reused for multiple games? Most games don't need to save that much data in the first place, after all.

## Enter the Turbo File

If you answered "memory cards" earlier, then you have the right idea. There was a predecessor to those, however.

ASCII Corporation decided to solve this problem in 1986 with the Turbo File (TF) for the Famicom. This is a small black box that plugs into the Famicom's expansion port (or the OPTION port on the ASCII Stick II Turbo, if you were an ASCII fanatic) and provides 8KiB of RAM backed up by two replaceable AA batteries. A power LED and write protect switch are also present.

![Photo of the Famicom Turbo File.](https://cdn.famiwiki.net/4/4f/Turbo_File.jpg)

(Source: [FamiWiki](https://famiwiki.net/wiki/Turbo_File))

19 Famicom games ending up supporting the Turbo File. Popular games and franchises include:
- Wizardry series
- Best Play Pro Yakyuu series
- Derby Stallion series
- Downtown Nekketsu Monogatari (i.e. River City Ransom)

Three years later, ASCII released the Turbo File II (TFII). This version upgrades the RAM capacity to 32KiB (split into four 8KiB banks selected by a switch). It also features its own slot for special Data ROM packs which could provide additional content to games as if it were hard-coded save data. Only two packs were ever distributed through mail-order and giveaways - these are the '89-Apr. and '90-Jun. packs for certain Best Play Pro Yakyuu games which added new team data (similar to the Kogame expansion carts for Sunsoft's Nantettatte!! Baseball). Pro tip: don't look up second-hand prices for these things, assuming you can even find listings for them.

![Box art for the Famicom Turbo File II.](https://cdn.famiwiki.net/4/49/Turbo_File_II_Accessory_Box_Art.jpg)

(Source: [FamiWiki](https://famiwiki.net/wiki/Turbo_File_II))

Now if you thought this was it for the FC TF devices, you are dead wrong.

## Next-Gen Transfers

ASCII followed this up on the Super Famicom by releasing the Turbo File Adapter in 1992. Yes, it does exactly what you think it does - it makes the FC TF devices usable via the SFC's controller port. Talk about being resourceful!

![Photo of the Turbo File II and Turbo File Adapter.](https://pbs.twimg.com/media/HDnXI7mbEAIg9lT.jpg)

([Source](https://x.com/Inucream02/status/2033894153403437187))

The popularity of Wizardry in Japan lead to an interesting feature in one of its SFC entries, Wizardry V: Heart of the Maelstrom. Using the adapter, one could transfer characters from the FC games and use them in the brand new adventure. I should remind you that this was before the gen 2 Pokémon games.

![Wizardry V's Turbo File option.](/assets/images/Wizardry_V_TurboFile_option.png)
![Wizardry V's Turbo File save menu.](/assets/images/Wizardry_V_TurboFile_menu_save.png)
![Wizardry V's Turbo File import menu.](/assets/images/Wizardry_V_TurboFile_menu_import.png)
![Wizardry V's character transfer menu.](/assets/images/Wizardry_V_TurboFile_move_character.png)

('PG' stands for Proving Grounds of the Mad Overlord, the first FC entry.)

The FC TF's 8KiB banks weren't going to cut it forever, though. 1994 saw the release of the Turbo File Twin, providing the previous interface as four 'TFII' mode banks alongside a brand new 'STF' mode which supports a whopping 128KiB of memory.

![Photo of the Turbo File Twin.](https://snescentral.com/0/9/0/0908/TurboFileTwinBox.jpg)

(Source: [SNES Central](https://snescentral.com/article.php?id=0908))

The SFC iteration saw support in the RPG Tsukool series alongside the Wizardry and Derby Stallion series. Having the extra space to back up and share one's creations would have been a life-saver, if you ask me.

## Portable Files

The TF fun did not stop there. The Turbo File GB and Advance were released in 2002/2004 and boasted 1MiB of flash save capacity *plus* a 1MiB expansion. That's large enough to fit entire GB/GBC games!

![Photo of the Turbo File GB & Turbo File Advance.](https://shonumi.github.io/articles/turbo_5.png)

([Source](https://shonumi.github.io/articles/art18.html))

Both versions use a link cable interface and work almost identically. Sadly, supported games were few and far between:
- RPG Tsukool GB
- RPG Tsukool Advance
- Derby Stallion Advance

Unfortunately, the 2000's saw ASCII change ownership and subsequently dissolve. The Turbo File Advance was released by Sammy for this reason.

## Honourable Mention: IGS Battle Box

ASCII wasn't the only company to produce an external save device for the Famicom. IGS released the Battle Box on 1990-12-20. 4 games support the device:
- Battle Stadium: Senbatsu Pro Yakyuu (pack-in)
- Armadillo
- J-League Fighting Soccer: The King of Ace Strikers
- Seiryaku Simulation: Inbou no Wakusei: Shancara

The Battle Box mounts two 256-byte microwire EEPROMs for a total capacity of 512 bytes. Not much compared to the TF, but still enough to have multiple game saves coexist. The address/byte/bit order used in games is an absolute mess, though, so I made a Python [save file lister](https://gist.github.com/TakuikaNinja/9dfb280275690c33801a80376b8456f8) which automatically handles the descrambling.

![Box art for the IGS Battle Box.](https://cdn.suruga-ya.com/database/pics_light/game/160001290.jpg)

(Source: [Suruga-ya](https://www.suruga-ya.com/en/product/160001290))

## Homebrew Potential

My obsession with Turbo Files began in April 2026 when I made a program that can dump or rewrite Turbo File data via FDS disks: [FDS-TurboFile-Dumper](https://github.com/TakuikaNinja/FDS-TurboFile-Dumper)

Both things were released in 1986, so it's completely period-appropriate. You could even view/edit the data natively using Tonkachi Editor if you really wanted to!

![Screenshot of the FDS Turbo File dumper/rewriter program.](https://forums.nesdev.org/download/file.php?id=30894)

In May, NovaSquirrel [researched the Turbo File Adapter/Twin](https://forums.nesdev.org/viewtopic.php?t=26627) hardware in order to [implement it in MesenCE](https://github.com/nesdev-org/MesenCE/pull/109) (the community-maintained iteration of the multi-system debugging emulator). I assisted with testing by performing the Wizardry V transfer. (That's how I got the screenshots for this post and the [TCRF article](https://tcrf.net/Wizardry_V:_Heart_of_the_Maelstrom_(SNES)#Support_for_Turbo_File_Devices), BTW)

Later on, I made some Python scripts to list save files within [TFII](https://gist.github.com/TakuikaNinja/64ba846b38d211edc6c785e5b64406a6) and [STF](https://gist.github.com/TakuikaNinja/1561680f9b27e59570c70a37a282c1d1) mode save dumps. NovaSquirrel also made a native [Turbo File Manager](https://code.novasquirrel.com/Maffi/TurboFileManager) for the TFII/STF modes.

![Screenshot of the SFC/SNES Turbo File Manager's menu.](https://forums.nesdev.org/download/file.php?id=31260)
![Screenshot of the SFC/SNES Turbo File Manager's file browser.](https://forums.nesdev.org/download/file.php?id=31256)

I think it would be really interesting to have homebrew games support TF devices. A simple way to have it work on both the FC and NES would be to save/load encoded passwords. This way, the TF implementation can benefit from protections provided by the password encoding, and players without the device can fall back to written passwords without compromise. A game could even pull a Hideo Kojima and secretely read shared save data from the device to break the 4th wall. (e.g. "So you actually enjoy Castle Excellent?")

The GB and GBA versions are yet to receive extensive research and emulator support but I can already see the potential in abusing the link cable protocol for a network store using homebrew peripherals such as [GB-Link](https://gblink.io/). Theoretically, it should be possible to have the Turbo File GB linked to a Super Gameboy 2 inserted into the SFC with a connected Turbo File Twin. Upload custom SFC code, and now you have way too much storage to play with!

Network-enabled or not, new clones of these devices in general would also be quite cool! That would ensure availability in an era where the GB/GBA versions are already rare and the FC/SFC versions are dwindling in supply thanks to battery corrosion. It would probably help with studying the unused capacity extensions found in games using the STF mode, too.

## Closing Thoughts

The TF line of external save devices were ahead of their time, yet there isn't much English documentation and discussion for them. I wanted to remedy that, so I started with this blog post. When I have the proper budget and equipment in the future, I really want to have a go at making a video covering the devices alongside demonstrating the FC->SFC transfer.

## Next Time...

I should probably talk about the FDS again soon.

