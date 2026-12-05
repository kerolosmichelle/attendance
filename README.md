# attendance

Live: https://attendance-fawn-pi.vercel.app

A small attendance and hours tracker I use with the team I work with. Pick a person, clock them in and out, add or remove hours by hand, and see the totals for today, the week and the month. Everything can be exported as CSV.

## How it works

One HTML file with the markup, styles and logic inside. No backend and no build step.

- The people list and their four-digit codes are at the top of the script.
- Records are saved in the browser's localStorage, so the log stays on the device that was used.
- Exports go out as CSV, one row per day.

It is a personal tool, not a multi-user app: there are no accounts and nothing is sent to a server.

## Running it

Open `index.html` in a browser.
