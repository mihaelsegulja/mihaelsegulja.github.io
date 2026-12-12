---
title: "Syncing my Obsidian vault between PC and Android with Syncthing"
description: "How I stopped fighting Obsidian sync and landed on Syncthing."
pubDate: 2026-12-06
---

## Intro

For years I've been looking for the "ultimate note-taking app", or better said, the note-taking app that fits my needs:

- taking notes *(duh)*
- task management of some sort
- free
- cross-platform sync

None of the apps I tried over the years managed to convince me to stick with it: either the mobile version sucked, it didn't have all the features I wanted, or the whole philosophy just didn't suit me.

Then I found my "endgame" note-taking app: Obsidian. I fell in love with its plugin ecosystem, its local-first approach, and most importantly, its philosophy of letting the user adapt it to their needs, like writing system, note organisation, themes, plugins... and yet it can still be just a simple note-taking app. I occasionally try out different approaches and new plugins, but my core workflow is complete and works.

## The itch

Although Obsidian is now one of my must-have apps, one pain point remained: vault sync between devices. In my case, an Android phone and a PC.

I tried a few solutions, like storing my notes in a remote VCS (GitHub) and then syncing to a cloud storage, but none of them felt polished on mobile. So I finally tried Syncthing.

Before that, though, I had to rethink what I was actually trying to achieve. I don't use Obsidian on more than one device at the same time. On mobile, I mostly use it for on-the-go notes: reading while commuting, preparing for an exam, writing a quick shopping list. So I ended up with the following setup:

- the vault lives on my desktop
- sync between desktop and mobile is handled by Syncthing

## Setup

In short, setting up Syncthing took no more than 15 minutes. The steps below are what worked for me.

### Desktop

1. Install Syncthing. On openSUSE I just ran `sudo zypper in syncthing syncthingtray`.
2. Do the actual setup through the web UI at `localhost:8384`. The tray icon is a nice-to-have; the web UI is where the real configuration happens.
3. Add your phone as a device. Grab the device ID from the phone's Syncthing app.
4. Pick the vault folder to share and choose which device to sync it with.

### Mobile (Android)

1. Install Syncthing-Fork from F-Droid.
2. Add your desktop as a device (same ID exchange, just in the other direction).
3. Accept the folder that the desktop offers.
4. Point the Obsidian mobile app at the synced folder.

### End result

Here's the end result on Android:

![Obsidian synced on Android](./media/obsidian-sync-android.png)

And on desktop:

![Obsidian synced on desktop](./media/obsidian-sync-desktop.png)

## Conclusion

Syncthing is peer-to-peer: no account, no central server, and the files live directly on my devices. After a few months of usage, I can actually say it works well. I don't even think about it anymore.
