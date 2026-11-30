# H3Board

A shared kanban board and time plan for our final apprenticeship exam, with live sync between everyone.

**Live:** https://casperjensen101.github.io/h3board/ (password protected)

## Features
- Kanban board and hour or week time plan
- Assign tasks to team members or to everyone
- Live sync with change pop-ups and a history log
- Export to Word or Google Docs

## Tech
A single `index.html` on GitHub Pages, with Firebase Firestore for data and Firebase Authentication for the group login.

The `firebaseConfig` in the code is public by design, and the key only works from this site. The password is not stored in the repo.
