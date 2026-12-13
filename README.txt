FLUFFY CHAT - installable app (PWA)

WHAT THIS IS
A Progressive Web App. Once hosted on any https website, it can be installed on
Android (and iPhone) like a normal app, with its own icon, full screen, and it
works offline.

FASTEST WAY TO GET IT ON YOUR PHONE (free, about 5 minutes)
1. Create a GitHub repository and upload every file in this folder
   (index.html, manifest.webmanifest, sw.js and the 3 icon-*.png files).
2. In the repository: Settings > Pages > Deploy from branch > main > / (root) > Save.
3. After a minute GitHub shows your link (https://Drama-King.github.io/fluffy-app/).
4. Open that link in Chrome on your phone, tap the 3-dot menu, then
   "Install app" (or "Add to Home screen"). The Fluffy icon appears on your phone.
   Netlify Drop (app.netlify.com/drop) also works: drag this folder onto it.

WANT A REAL .APK FILE?
After step 3, go to https://www.pwabuilder.com, paste your link, and choose
"Package for stores" > Android. It builds an APK/AAB you can install or publish.

WHAT WORKS IN THE INSTALLED APP
- Create account / Log in screen (accounts are saved on this phone only; tap the
  profile button at the top to log out or delete the account)
- Chat rooms (Chat, Jokes, Facts, Ideas, Advice) on this device with built-in
  local Fluffy Pal replies (no external AI connection required)
- Story room: type both sides of a chat, pick the name, first-letter avatar
- Select, copy, forward, delete, swipe to reply, reactions
- Works offline, fluffy theme, full screen

WHAT DOES NOT WORK YET (needs a server)
- Accounts that follow you to another phone, and password reset: these need a
  server (for example Firebase Authentication).
- Chatting live with other people across separate devices: a standalone app
  needs a backend or realtime database (for example Firebase).
- Live generative cloud LLM responses: require a backend endpoint holding a
  secret API key on a server.
