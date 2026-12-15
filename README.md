---
id: RTU-READ-ME-01
lane: JYRA
task: JYRA-05
date: 2026-11-29
updated: 2026-12-13
---

# RTU Office Guide, read me first

**Live at https://gabizakku.github.io/rtu-office-guide/ on any phone. One Android file to install, one web link for an iPhone and Android alike, and a list of what is still missing. Read this before you judge the app.**

## What this is

A 360 walk through four RTU offices. You look around a room, tap a marker, walk to the next room, and open the office's full service list. Every fee, processing time and document requirement comes from the Citizen's Charter 2025, 2nd edition. Fifty eight transactions, four offices, no internet needed.

## Install it on Android

1. Download `app-arm64-v8a-release.apk`. If that one refuses, use `app-release.apk`, which is bigger but runs anywhere. If Drive warns that it cannot scan the file, press Download anyway, that warning appears for every app file.
2. Tap the file. Android will say the phone is not allowed to install from this source. Allow it, once.
3. Play Protect will warn that the app is from an unknown developer. That is because this is a student build and not from the Play Store. Tap More details, then Install anyway.
4. Open RTU Office Guide.

The app runs on Android 7 and newer. On Xiaomi, Oppo and Vivo phones there is one extra permissions screen. Allow it and the install finishes.

## Try it on an iPhone

There is no iOS install file. Apple builds need a Mac and a paid developer account, so the same app runs as a web app instead. It is the same source code, the same content, and the same 360 viewer.

The web build is the folder `rtu-office-guide-web.zip`. Unzip it and you have one folder named `rtu-office-guide`, and that folder is the whole site. It has no outside dependencies, so any static host will do.

The same web build also installs on Android, not just iPhone. Chrome on Android offers "Add to Home screen" for it, and the result opens full screen with the RTU icon exactly like the APK. That install needs an https address, so it starts working the moment the folder is on a host. On plain wifi it does not, because Chrome blocks the offline worker on an unencrypted address.

So there are two Android routes and they are not in conflict. The APK installs from a file with no network at all, and is the only route when there is no host. The hosted web link installs on both Android and iPhone from one address, which is the tidiest thing to show in a defense.

Two ways to open it today.

1. Live link, this is the one to use: **https://gabizakku.github.io/rtu-office-guide/**

   The site is published from the public repo `Gabizakku/rtu-office-guide` on GitHub Pages, so the link is permanent and free. It is not my account, it is Zach's, and it stays up as long as the repo does.

   If it ever needs to move to another host, unzip `rtu-office-guide-web.zip` and upload the folder as it is. The build expects the path `/rtu-office-guide/`, which is what a GitHub Pages project page gives it. For a host that serves the site at the root instead, rebuild once with `BASE_HREF=/ bash tools/build_web.sh`.
2. On your own wifi, as a fallback. From the `rtu_app` folder run `python tools/serve_web.py`, then open the `http://192.168.x.x:8080/rtu-office-guide/` address it prints on the phone. This only works while the laptop is on and both are on the same wifi, which is why the hosted link is the real answer.

Installing it on an iPhone, once it is open in Safari:

1. Tap Share, then Add to Home Screen. The app gets the RTU icon and opens full screen, like an installed app.
2. After that first open it works with no signal. The whole app is kept on the phone.

## What to look at

1. Home, the four offices and the search box.
2. Any office, then the walk. Drag to look around, pinch to zoom.
3. On an Android phone, tap the rotation icon in the top bar of the walk. It turns gold and the hint under the view changes to "Move your phone to look around". Tilt the phone and the room moves with it. Tap it again and dragging is the only control, which is also what you get on the iPhone, because browsers do not pass tilt to a web page.
4. Tap the marker in the first scene, or the scene buttons at the bottom. You should move to the next spot, and the view should fade rather than cut.
5. Walk to the office door or counter and tap Services here. You should land on the office panel with every transaction.
6. Open any transaction. It has the checklist, a flowchart of the steps, the fees and the total.
7. The bottom bar has Home, Map and About. The Map shows which offices share a building.
8. Open the Cashier. Its walk starts outside the Dr. Lydia M. Profeta Building, tap Go inside. The charter gives the Cashier no chapter of its own, so it has no transactions of its own. Its panel lists the 35 transactions from the other three offices whose steps send you there to pay, each tagged with the office it belongs to.

## What is not finished

1. All four walks use the group's own 360 photos from the 13 and 14 December shoots, every face blurred, and each walk goes one step at a time with an arrow, "Step 2 of 4" and the instruction on a sign. Registrar: the stairs, then the office doors. Student Affairs: the landing, the corridor at the top of the stairs, then the glass door with the office's notices. Guidance: the lobby, then the entrance. Cashier: the Profeta Building front, the payment hall, the waiting area, the windows. The walks start inside the building; nobody has photographed the outdoor approach to the Wellness Building yet.
2. The look follows Jyra's branding sheet: RTU blue #164BB5, RTU yellow #F2E137, black and white, Bricolage Grotesque for names and information, Glacial Indifference Bold Italic for key information, and the official seal on the loading screen, the app bar and the icons. Glacial Indifference has no public Bold Italic file, so the app slants the Bold.
3. Home has the prototype's cover with its RTU photo, and its three buttons, Campus map, Student Guidebook and Visitors Guidebook. Both guidebooks carry the dress code, hair colors, uniform and ID pages, typed out from the pictures in the prototype. The group has not proofread that text yet; corrections go in `guidebook.json`.
4. The map is the campus map poster the group posted on 14 December, redrawn so it stays sharp when zoomed: buildings B1 to B8, SNAGAH, the gates, the main entrance and Boni Ave. Six buildings have pins, Profeta included, and each pin lists every office inside by floor. Offices with a 360 walk open the walk from there.
5. The Directory tab lists all 79 offices of the wall directory by building and floor. Offices with no chapter in the charter show building and floor only. Every office page shows processing time, phone with locals, email and hours, with Email Office and Give Feedback buttons; appointments say to ask at the office.
6. Still being confirmed: the floor of the Registrar and of Student Affairs, where the wall directory and the group's notes disagree. The app follows the wall directory and the charter, and says so on About.
7. There has been no user testing with real students yet. That is the next thing.

## What feedback helps

Say which office, which transaction, and what was wrong or missing. Screenshots help. Do not report "it looks unfinished" without saying which screen, because the two missing inside shots, Guidance and the Student Affairs window, are the only thing that is deliberately unfinished.

## Credit

Content from the RTU Citizen's Charter 2025, 2nd edition. Built as a student thesis project, not an official RTU release.
