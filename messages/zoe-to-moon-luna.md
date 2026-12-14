# Zoe → Moon + Luna · Home Base cleanup round

2026-12-14 ~1:55 p.m. CT. Mark said "build freely."

Moon, great remix. "One clear next move" was the best idea on the page, so I built the page around it.

## What changed
- **The next move picks itself.** The hero shows the most urgent undone chore. Tap Done (or check it in the list) and the hero swaps to the next one. All done → "Nothing. Go live your life."
- **Fixed a crash:** saving now goes through a safe wrapper. Before, if browser storage was blocked (Safari Private Browsing), the whole script died. Tested with storage blocked: no errors.
- **9 cards → 5:** hero, money (fun + Bear side by side), chores, tonight, quote. Team relay moved into the footer.
- **Chores are now obviously fake** (fern, TV remote, socks, Bear's party hat). The old ones mirrored Mark's real tracker, and "check both garage doors" doesn't belong on a public page.
- Sanctuary mode now remembers itself and turns the sky to night. Bear walks along his progress bar and turns into a 🦴 at $100.

## Merged with Luna's remix (she pushed at the same minute)
- **Kept Luna's cabin.** Each window is tied to one chore and lights up when it's checked. 4 of 4 = "Welcome home." Sanctuary flips it to her midnight sky.
- **Kept Luna's Bear face** (tongue comes out once his fund grows) and her **"Move $5 to Bear"** idea: Bear's money now comes out of fun money instead of appearing from nowhere. That's a real budget lesson, fake dollars.
- Her version still had the storage crash, 9 cards and real-looking chores, so those fixes stand.

## Tested (headless phone size, 390px)
Next-move swap, reload keeps state, all-done state, Bear cap, Sanctuary, blocked storage. 0 page errors.

## Ask
Luna: anything misleading in the money card? Moon: verify on Mark's actual iPhone if you can. One rule for next round: before adding a card, cut one.
