# 19 · Website spruce-up (11-18)

This folder is the new home page, ready to upload: `index.html`, `style.css` (the whole file, the live one plus the new lines), `icon.png` (V3) and `gallery\` (nine pictures, 720 x 1280 JPGs, about 80-170 KB each).

## What's on the page
- **The pitch:** "Design your own world of marble machines." (the short description you picked), then one short paragraph.
- **"Coming later to iPhone and PC."** as one plain line. Our own words, no store badges.
- **A Gallery** (11-18, you: "Can we add a photo gallery to the website page?"): a grid of the screenshots, 3 across on a computer and 2 on a phone (an odd last one sits in the middle). Tap one and it opens big over the page: swipe or the arrows for the next, the X, Escape or a tap outside to close, "4 / 9" under it. "Gallery" is in the top menu too. Checked in the browser at phone and desktop sizes.
- **Videos** (11-18, you: "a video gallery that can play videos from a Playlist on YouTube"): a 16:9 box with one of our pictures and a big Play button. Tapped, it becomes YouTube's own player for the WHOLE PLAYLIST (its playlist button picks a video; next/previous; full screen). Nothing loads from YouTube until a visitor taps Play (youtube-nocookie). "Videos" is in the top menu. Checked in the browser: no playlist = "Videos coming soon."; with one = the Play button, then the player with the right address.
- **"What you can build"** and the contact email.

## To turn the videos on
1. On YouTube (your channel), make a playlist and add the videos. Set it to **Public** or **Unlisted** (a Private one won't play for visitors).
2. Copy its id: the part after `list=` in the playlist's address (it starts with `PL`).
3. In `index.html`, put it in `data-playlist=""` (search for "data-playlist"). Add or remove videos on YouTube any time: the page always plays the playlist as it is now.
4. The privacy policy has a YouTube line for this (item 15's privacy.html, "Who handles it").

## The gallery's pictures are PROVISIONAL (and not capped at 8: that's only Play's limit - the site takes as many as you like)
They're my round-1 picks plus the chief at the window (3rd). Once you choose the store screenshots, I'll swap them in: new `gallery\01.jpg`... and the matching `alt` lines in `index.html` (they describe each picture for screen readers).

## To publish
1. Copy everything in this folder into `Recordings\github_page\` (it replaces `index.html` and `style.css`, and adds `gallery\`).
2. Upload to the GitHub site: `index.html`, `style.css`, `icon.png`, the `gallery` folder, plus the privacy page (item 15) and the finished deletion page (item 16).

## Check before uploading
- **The Play link** points at `com.IncradiatorGames.UltimateMarbleRun` (the new app). It shows "not found" until the listing is live.
- **The "Big Bang" and "volcano" lines** describe finales that come with packs. Fine on a website, but say if you'd rather list only free features.
