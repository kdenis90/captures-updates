# Captures: downloads and updates

This repo holds the released copies of Captures, a Mac menu-bar app for screenshots and screen recordings, and its
page: **https://kdenis90.github.io/captures-updates/** (what it does, how to install it, and what's new in each
version). It holds no source code of Captures: only that page, the update feed (`appcast.xml`) each copy of Captures
reads to update itself, and each version's disk image under [Releases](https://github.com/kdenis90/captures-updates/releases),
beside the source of the open-source programs it bundles that their licenses ask for (FFmpeg's, and pngquant's).

**Download:** [Captures.dmg](https://github.com/kdenis90/captures-updates/releases/latest/download/Captures.dmg) (the
newest version; macOS 14 or later).

**The first time:**

1. Open Captures.dmg and drag Captures to Applications, then open it from Applications.
2. macOS says it couldn't verify Captures: click **Done**.
3. **System Settings › Privacy & Security › Open Anyway**, once.
4. Allow Screen Recording when macOS asks, and the rest from the welcome as you need them.

After that, Captures updates itself: it checks once a day and installs a new version when you quit it.
