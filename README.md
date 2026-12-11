# Cycle: a simple period tracker

A private period tracker that runs in the phone's browser and installs to the home screen. No account, no server, no tracking: all data stays in the browser on that one phone.

## What it does
- **Today:** a cycle ring with the period days, fertile window and today's position, plus "days until period", the current phase, and short tips (including tips for a partner).
- **One-tap logging:** "Period started today" fills in each day until "Period ended" is tapped. Any day can be edited in the calendar (flow, symptoms, mood, note).
- **Predictions:** next period, fertile window and ovulation, from the average of the last 6 cycles (28 days and 5 days until there is data).
- **Phone reminders:** adds the next periods to the phone's calendar, with alerts 1 to 3 days before and on the day. Optional fertile window and discreet titles.
- **Insights:** average cycle and period length, recent cycles as bars, a health check against NHS ranges, most logged symptoms, and a summary to copy for a doctor.
- **Learn:** short facts and "see a doctor if" guidance, with sources (NHS, UCL).
- **Backup:** save and restore a backup file; delete all data.

## Files
| File | What it is |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | Home-screen app name and icons |
| `sw.js` | Lets the app open without internet |

## Put it on the phone
**Live:** https://notforuse130-sketch.github.io/Period-tracker/ (GitHub Pages from `main`; the address is case-sensitive). To update it, commit and `git push`.

To host a copy elsewhere, the app needs an HTTPS address. Free options:

1. **GitHub Pages:** make a new repository, upload these files, then go to Settings → Pages → "Deploy from a branch" → `main` / root. The address will be `https://<username>.github.io/<repo>/`.
2. **Netlify Drop:** drag this folder onto https://app.netlify.com/drop.

Then on the phone:
- **iPhone:** open the address in Safari → Share → "Add to Home Screen". Always open it from that icon: Safari can clear website data that isn't opened for 7 days, but Home Screen apps keep it.
- **Android:** open in Chrome → ⋮ → "Install app".

Open Settings in the app and tap **Add to phone calendar** (iPhone shows "Add All"). Do it again after each new period so the dates stay accurate.

## Test locally
```bash
cd period-tracker && python3 -m http.server 8765
```
Open http://localhost:8765 (the iOS Simulator reaches it at the same address).

## Notes
- Data key in localStorage: `period-tracker-v1`. Keep the key and fields when changing the app, so saved data still loads.
- Estimates only. Not medical advice and not birth control.

## Changelog
- 2026-12-12: Published on GitHub Pages. Fixed the date field running off the screen on iPhone.
- 2026-12-12: First version: cycle ring, one-tap logging, calendar, predictions, calendar reminders (.ics and Google Calendar link), insights and health check, Learn page, backup, offline support, home-screen install.
