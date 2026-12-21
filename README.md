# Seeds of Increase: Interactive Edition 🌱

*The parables of Jesus and what they teach about true prosperity*, by **Engr. (Dr.) Joseph Yusuf ONNI**.

🌐 **https://onnijoseph.github.io/seed-of-increase/**

## Access 📖

The book is open now. Readers create a free account or sign in, and the book opens.

The book (`book.enc`) and the printable edition (`pdf.enc`) are encrypted. The key is released only to signed-in readers. The database rules enforce this, not the page.

## Accounts 👤

Sign-in uses the same Firebase project as the author's CCC study guide and Kingdom Principles (`celestial-constitution`). One account opens all three books. This book's progress is saved under `progress.si` in each reader's own record, so the books never overwrite each other. The database rules live in the CCC study guide repository; this site needs no extra rules.

## Files 📁

| File | Purpose |
|---|---|
| `index.html` | Page shell with the launch gate |
| `gate.js` | Countdown, sign-in and sign-up, decrypts the book |
| `account.js` | My account page and progress sync |
| `book.enc`, `pdf.enc` | The encrypted book and printable edition |
| `firebase-config.js` | Public Firebase web settings (not secret) |
| `share.jpg` | Preview image shown when the link is shared |
| `vendor/` | Firebase web libraries |

© Engr. (Dr.) Joseph Yusuf ONNI. All rights reserved.
