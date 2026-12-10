> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Your phone (FRIDAY Mobile)

The installer offers pairing at first login unless you untick it (the "What may FRIDAY do?" step). FRIDAY OS installs [FRIDAY Mobile](https://github.com/sreevarshan-xenoz/friday-mobile), FRIDAY's phone app, which shows this computer on your Android phone and lets the phone act as its screen, keyboard and remote. It stays off until you turn it on: `friday phone on` asks first, starts it in your session and prints a PIN to enter in the FRIDAY Mobile app on the phone (`friday-mobile-…-android-arm64.apk` from its releases); `friday phone off` stops it and `friday phone status` says where it stands.

Once a phone is paired and has "Answer my questions" turned on (its Devices page; it is off by default), FRIDAY's questions before it does anything that deletes or sends also go to the phone as a notification. Answer on either one: the first answer wins. No on the phone is one tap; Yes needs the phone's fingerprint or screen lock, so a phone without one can only say No. With no phone set up, nothing changes.

To ask FRIDAY from the phone, add a deck button in FRIDAY Mobile's Settings ("Deck buttons"): a label like "Ask FRIDAY" that presses `super+y`. A tap on the phone opens FRIDAY's ask box on the computer, as if you had pressed the key.

With a phone paired in FRIDAY Mobile, the desktop pet shows on the phone's home screen with its mood, one fixed line and a Pet button (`friday feature phone-pet off` hides it; it is always hidden in private mode).

Under a computer's menu on the phone, **What FRIDAY did** lists the latest things FRIDAY did on its own (secrets masked, 120 characters per line) and offers **Undo** for file writes that still have a kept copy; hard-stop actions are never undone from the phone (`friday feature phone-undo-feed off` turns it off).

When your paired phone reconnects after 15 minutes or more apart, the while-you-were-away card also counts how many things FRIDAY did on its own since you left (counts only, no action text; tapping opens **What FRIDAY did**; `friday feature arrive-card off` turns that count off).

While linked, the computer reports how many coding agents are running (counts only; no titles, windows, or paths): when the link drops for 60 seconds after being up, the phone shows one quiet dismissable card per leave if agents are still running, cleared when the link returns (`friday feature walk-away-card off` turns the report off).
