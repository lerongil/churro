CHURRO - installable web game
=============================

This folder is the whole game. Put it on any web host that serves files over
https and it becomes a link people can open, play, and add to their home screen.

PUT IT ONLINE (free, about a minute)
1. Go to https://app.netlify.com/drop
2. Drag this folder (or the zip) onto the page.
3. You get a link ending in netlify.app. That link is the game.
   Sign up for a free account when asked if you want to keep the site
   and choose its name.
Any other static host works the same way (GitHub Pages, Cloudflare Pages...).
Upload the files exactly as they are, keeping the icons folder.

INSTALL IT ON A PHONE
- iPhone/iPad (Safari): Share button, then "Add to Home Screen".
- Android (Chrome): tap the "Install" prompt in the game, or menu > "Add to Home screen".
After the first visit, solo play works with no connection.

PLAY ONLINE WITH A FRIEND
1. Pick ONLINE, then "Create a room". You get a 4-letter code.
2. Tap "Send invite" to share a link, or just tell your friend the code.
3. They open the link, or pick ONLINE and type the code. The match starts.
Online play needs an internet connection on both sides. It connects the two
players directly using the free public PeerJS service, so there is no server
for you to run, but that service has no uptime guarantee.

UPDATING THE GAME
Upload the new files over the old ones. Players get the new version the next
time they open the game while online.

FILES
index.html            the game
manifest.webmanifest  name, icon and full-screen settings for the installed app
sw.js                 offline support
peerjs.min.js         online connection library
icons/                app icons
LICENSES.txt          credits for the bundled library and typeface
