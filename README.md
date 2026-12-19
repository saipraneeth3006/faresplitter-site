A trip expense splitter. One friend pays at each stop; the app works out each person's share and tells everyone who should pay whom, using the fewest possible transfers.

Built for the CodeChef VIT Chennai Student Chapter Web Development recruitment task ("The Arunachal Trip Expense Splitter").
## Features
- No sign-up: you just enter your name.
- Create a group by choosing how many friends to add and typing their names. Add more members later.
- Add an expense with a name, amount, who paid, and who shared it:
  - **Equal split** among selected friends (for example all 4, or only the 3 who took the cab).
  - **Custom split** with an exact amount per person.
- Balance dashboard: total spent, each person's net status, and "You owe" / "You are owed" totals.
- **Minimum-transfer settlement:** "Who owes whom?" shows the fewest payments that settle everyone.
- **Settlement tracker:** record full or partial payments, and balances update immediately.
- **Exact paisa math:** ₹100 among 3 people never loses or creates ₹0.01.
- Full expense history per group, and a responsive layout for laptop, tablet and mobile.

## Tech stack
HTML, CSS and vanilla JavaScript in a **single file** (`index.html`). No frameworks, no build step, no dependencies.

The calculation logic (the "backend" layer) lives in the same file. Data is stored in the browser's `localStorage`.

DEPLOYED LINK : https://faresplitter-site.vercel.app/
