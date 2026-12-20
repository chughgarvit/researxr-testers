# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## The app: ResearXR Events, at ICDCN 2027
ResearXR Events is a conference app for researchers. One account works for many conferences: you find
a conference by searching for it, confirm your registration, and then get its programme, speakers,
venue map, chats and more. You are testing it for ICDCN 2027 (4-7 January 2027, NITK Surathkal, India;
times are India time). The data is the real conference programme on the live server.

Signing in
- Sign in with the test e-mail and password in your goal. Do NOT create a new account: sign-up now
  needs an e-mail code you cannot read. You may open the sign-up screen to check it looks right, then go back.
- Then search for "ICDCN" and join ICDCN 2027 with the registration ID in your goal. Each ID works once.
  Also try a search that should match nothing (like "zzqx"): it must not show ICDCN.

## What to check
1. First launch, sign-up, finding and joining ICDCN 2027.
2. The persona's goal (personas.json, `goal`).
3. The researcher page: open a keynote speaker, a panel moderator and a paper presenter. Check their
   talks and papers here, roles, links, "open to", message / request a meeting / save / note actions.
4. Correctness against what a conference app must get right: session times in India time, the right
   day, the hall and floor of each session (parallel sessions marked A are in the Seminar Hall, B in the
   Senate Hall), speaker names and photos, keynote titles. Note anything inconsistent between two screens.
5. The event's look: the ICDCN logo and the lighthouse photo should appear on the event card and the
   event home; sponsors should be easy to find. A blank card or a missing logo is a finding.
6. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar, large text, dark mode.
7. Empty and error states: empty lists, wrong input, a search with no result.
8. Accessibility (see `screen.py`'s accessibility check line).

Out of scope: organiser and volunteer tools (you are an attendee), the camera (badge scanning), AR
navigation, and deleting your account. Be polite in anything you post: other people can read it.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
