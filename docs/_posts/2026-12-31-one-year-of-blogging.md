---
title: "One Year of Blogging"
date: 2026-12-31 19:34:49 +1300
tags: update reflection Famicom NES FDS SFC SNES
---

A reflection on my activities in 2026.

## Where'd the Year go?

I'm pretty sure I only just set this blog up the other day, how has it already been over a year since that? Between all the projects and IRL activities this year, I haven't had a lot of time to write blog posts. (Not that I'm doing this for clout or anything, it's just another hobby and form of self-expression)

## Reverse Engineering & Research

The year started with a disassembly of [Sunsoft's Disk Control Program](https://github.com/TakuikaNinja/DiskControlProgram) where I figured out the serial protocol and command format it was using to manage disk files. Then in August I archived an [FDS disk copier program](https://archive.org/details/fc-disk-copy-tool) that was originally published in hacking magazines. Much of the rest of the year was spent researching the FDS, along with bringing over info for FC/NES and SFC/SNES peripherals from nocash's documentation over to the NESdev/SNESdev wikis. NovaSquirrel kindly acquired and provided hardware testing for many SFC peripherals, so the new pages for things like the Barcode Battler II Interface, Twin Tap, Hissatsu Pachinko controller, and Voicer-kun should be more accurate now. (Not to mention the Turbo File Adapter/Twin research) The next SFC peripheral to investigate is the Lasabirdie golf set, though I doubt emulators will ever simulate the thing due to essentially having motion/gyro inputs be required by a single game. (best I can think of is to use Wii remotes)

There were also a lot of miscellaneous findings in commercial software that I was involved with:
- [Hidden Team codes in Ken Griffey Jr.'s Winning Run (SNES)]({% link _posts/2026-04-03-play-hard.md %})
- [Manual OAM updates in early Sunsoft titles](https://forums.nesdev.org/viewtopic.php?t=26574)
- [Yoshi's Cookie seemingly being a rushed UxROM to MMC3 port](https://forums.nesdev.org/viewtopic.php?t=26203)
- [Split X/Y scrolling in Space Shuttle Project & Flight of the Intruder](https://forums.nesdev.org/viewtopic.php?t=26650)
- N163 IRQ issue on EverDrive N8 PRO

## Software Projects

At least I made a cartridge program this year.

I have blog posts about two of my major software projects from this year:
- [Dreamful diskmag]({% link _posts/2026-03-06-dreamful-diskmag-devlog.md %}) (go read it if you haven't!)
- [Tambo sound driver]({% link _posts/2026-06-22-tambo-driver.md %})

The rest I haven't brought up much, so I'll list them here.

### FDS-NSFPlayer

[Source repo](https://github.com/TakuikaNinja/FDS-NSFPlayer)

This is a custom FDS software harness for playing back 2A03 and/or FDS NSF music. The memory restrictions are tighter than early hardware NSF players like the TNS-HFC1-E, so it's only really meant for small non-bankswitching NSFs. That said, it's  more than good enough to use with optimised tracker exports, or with custom sound drivers like Sabre or Tambo.

![FDS-NSFPlayer screenshot](https://github.com/TakuikaNinja/FDS-NSFPlayer/raw/main/img/example.png)

### FDS-TurboFile-Dumper

[Source repo](https://github.com/TakuikaNinja/FDS-TurboFile-Dumper)

You should know about my interest in the ASCII [Turbo File]({% link _posts/2026-11-05-turbo-file.md %}) by now. I finally got a Turbo File II + Adapter + Twin set as of writing, so I was able to use my dumper program on the real thing.

<blockquote class="mastodon-embed" data-embed-url="https://oldbytes.space/@TakuikaNinja/116362798905317958/embed" style="background: #FCF8FF; border-radius: 8px; border: 1px solid #C9C4DA; margin: 0; max-width: 540px; min-width: 270px; overflow: hidden; padding: 0;"> <a href="https://oldbytes.space/@TakuikaNinja/116362798905317958" target="_blank" style="align-items: center; color: #1C1A25; display: flex; flex-direction: column; font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Oxygen, Ubuntu, Cantarell, 'Fira Sans', 'Droid Sans', 'Helvetica Neue', Roboto, sans-serif; font-size: 14px; justify-content: center; letter-spacing: 0.25px; line-height: 20px; padding: 24px; text-decoration: none;"> <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32" viewBox="0 0 79 75"><path d="M63 45.3v-20c0-4.1-1-7.3-3.2-9.7-2.1-2.4-5-3.7-8.5-3.7-4.1 0-7.2 1.6-9.3 4.7l-2 3.3-2-3.3c-2-3.1-5.1-4.7-9.2-4.7-3.5 0-6.4 1.3-8.6 3.7-2.1 2.4-3.1 5.6-3.1 9.7v20h8V25.9c0-4.1 1.7-6.2 5.2-6.2 3.8 0 5.8 2.5 5.8 7.4V37.7H44V27.1c0-4.9 1.9-7.4 5.8-7.4 3.5 0 5.2 2.1 5.2 6.2V45.3h8ZM74.7 16.6c.6 6 .1 15.7.1 17.3 0 .5-.1 4.8-.1 5.3-.7 11.5-8 16-15.6 17.5-.1 0-.2 0-.3 0-4.9 1-10 1.2-14.9 1.4-1.2 0-2.4 0-3.6 0-4.8 0-9.7-.6-14.4-1.7-.1 0-.1 0-.1 0s-.1 0-.1 0 0 .1 0 .1 0 0 0 0c.1 1.6.4 3.1 1 4.5.6 1.7 2.9 5.7 11.4 5.7 5 0 9.9-.6 14.8-1.7 0 0 0 0 0 0 .1 0 .1 0 .1 0 0 .1 0 .1 0 .1.1 0 .1 0 .1.1v5.6s0 .1-.1.1c0 0 0 0 0 .1-1.6 1.1-3.7 1.7-5.6 2.3-.8.3-1.6.5-2.4.7-7.5 1.7-15.4 1.3-22.7-1.2-6.8-2.4-13.8-8.2-15.5-15.2-.9-3.8-1.6-7.6-1.9-11.5-.6-5.8-.6-11.7-.8-17.5C3.9 24.5 4 20 4.9 16 6.7 7.9 14.1 2.2 22.3 1c1.4-.2 4.1-1 16.5-1h.1C51.4 0 56.7.8 58.1 1c8.4 1.2 15.5 7.5 16.6 15.6Z" fill="currentColor"/></svg> <div style="color: #787588; margin-top: 16px;">Post by @TakuikaNinja@oldbytes.space</div> <div style="font-weight: bold;">View on Mastodon</div> </a> </blockquote> <script data-allowed-prefixes="https://oldbytes.space/" async src="https://oldbytes.space/embed.js"></script>
<blockquote class="mastodon-embed" data-embed-url="https://oldbytes.space/@TakuikaNinja/117872697892596348/embed" style="background: #FCF8FF; border-radius: 8px; border: 1px solid #C9C4DA; margin: 0; max-width: 540px; min-width: 270px; overflow: hidden; padding: 0;"> <a href="https://oldbytes.space/@TakuikaNinja/117872697892596348" target="_blank" style="align-items: center; color: #1C1A25; display: flex; flex-direction: column; font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Oxygen, Ubuntu, Cantarell, 'Fira Sans', 'Droid Sans', 'Helvetica Neue', Roboto, sans-serif; font-size: 14px; justify-content: center; letter-spacing: 0.25px; line-height: 20px; padding: 24px; text-decoration: none;"> <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32" viewBox="0 0 79 75"><path d="M63 45.3v-20c0-4.1-1-7.3-3.2-9.7-2.1-2.4-5-3.7-8.5-3.7-4.1 0-7.2 1.6-9.3 4.7l-2 3.3-2-3.3c-2-3.1-5.1-4.7-9.2-4.7-3.5 0-6.4 1.3-8.6 3.7-2.1 2.4-3.1 5.6-3.1 9.7v20h8V25.9c0-4.1 1.7-6.2 5.2-6.2 3.8 0 5.8 2.5 5.8 7.4V37.7H44V27.1c0-4.9 1.9-7.4 5.8-7.4 3.5 0 5.2 2.1 5.2 6.2V45.3h8ZM74.7 16.6c.6 6 .1 15.7.1 17.3 0 .5-.1 4.8-.1 5.3-.7 11.5-8 16-15.6 17.5-.1 0-.2 0-.3 0-4.9 1-10 1.2-14.9 1.4-1.2 0-2.4 0-3.6 0-4.8 0-9.7-.6-14.4-1.7-.1 0-.1 0-.1 0s-.1 0-.1 0 0 .1 0 .1 0 0 0 0c.1 1.6.4 3.1 1 4.5.6 1.7 2.9 5.7 11.4 5.7 5 0 9.9-.6 14.8-1.7 0 0 0 0 0 0 .1 0 .1 0 .1 0 0 .1 0 .1 0 .1.1 0 .1 0 .1.1v5.6s0 .1-.1.1c0 0 0 0 0 .1-1.6 1.1-3.7 1.7-5.6 2.3-.8.3-1.6.5-2.4.7-7.5 1.7-15.4 1.3-22.7-1.2-6.8-2.4-13.8-8.2-15.5-15.2-.9-3.8-1.6-7.6-1.9-11.5-.6-5.8-.6-11.7-.8-17.5C3.9 24.5 4 20 4.9 16 6.7 7.9 14.1 2.2 22.3 1c1.4-.2 4.1-1 16.5-1h.1C51.4 0 56.7.8 58.1 1c8.4 1.2 15.5 7.5 16.6 15.6Z" fill="currentColor"/></svg> <div style="color: #787588; margin-top: 16px;">Post by @TakuikaNinja@oldbytes.space</div> <div style="font-weight: bold;">View on Mastodon</div> </a> </blockquote> <script data-allowed-prefixes="https://oldbytes.space/" async src="https://oldbytes.space/embed.js"></script>

Hopefully I can get a cheap SFC cart for the Turbo File Twin soon. It'll be a while before I can justify the shipping for Wizardry games or flashcarts.

### Hori Tracker

[Source repo](https://github.com/TakuikaNinja/HoriTracker)

This is the input test program I made for the [HORI Track](https://www.nesdev.org/wiki/Hori_Track) controller (the one with the trackball). I made it on a whim for the [mapper 218 Lofi mini-jam](https://forums.nesdev.org/viewtopic.php?t=26795).

![Hori Tracker screenshot](https://github.com/TakuikaNinja/HoriTracker/raw/main/horitracker.png)

## MesenCE Contributions

[MesenCE](https://github.com/nesdev-org/MesenCE) was forked from the original Mesen2 debugging emulator this year. Sour, the author, was absent up to that point and the NESdev community needed to address issues with building/running it, among other important improvements. Thankfully, Sour has since returned and has been graciously helping us maintain it.

My major contributions to MesenCE this year were:
- RAMBO-1 & MIMIC-1/Namco 108 mapper fixes motivated by the Police Academy & Magical Puzzle Popils prototypes
- FDS accuracy & debugging improvements, including the DRAM refresh watchdog
- Famicom Network System Controller support & NES 2.0 default expansion device updates
- Testing for SFC Turbo File Twin support

I'm looking forward to contributing more when I'm able to. I have a branch in the works for the timer IRQ needed by Famicom Network System software, so that'll probably be next.

## Acquisitions

I was very fortunate with the retro finds this year:
- FDS Ravi & Navi
- ASCII Stick Super L5 (one-handed SFC/SNES controller)
- Tomee C2 console + DKC trilogy + Sailor Moon S fighting game
- Family BASIC keyboard - no cart, so I obviously had to test it with [Disk BASIC]({% link _posts/2025-12-25-fc-disk-basic.md %})
- Brook Wingman SNES/NES converter (so I can use a Switch arcade stick)
- Best Play Pro Yakyuu (not the Shin Data version, oddly enough)
- Turbo File II + Adapter + Twin

## Next Time...

Well, the next one was going to be about the FDS DRAM refresh watchdog I co-discovered but there's been a far more exciting development this month. [I2's ILine-PC and some of its FDS/PC-98 software](https://archive.org/details/i-line-pc) have been procured and dumped by famiac, so I've been digging into the code to figure out its capabilities.

That plus the nesdev compo '26 entry is probably going to take up the next few months, so the blog post will take a while. See you in 2027!

