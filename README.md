# H3Board

<img width="1228" height="776" alt="image" src="https://github.com/user-attachments/assets/bd2c80df-3e05-4670-b6d2-e67170b6d60d" />

A shared kanban board and time plan for our final apprenticeship exam, with live sync between everyone.

**Live:** https://casperjensen101.github.io/h3board/ (password protected)

## Features
- Kanban board and hour or week time plan
- Right-click a task to edit, move or delete it
- Confetti when a task is marked done
- Assign tasks to team members or to everyone
- Workload overview to keep tasks evenly shared
- See who is online and when everyone was last logged in
- Live sync with change pop-ups and a history log
- Export to Word or Google Docs
- Backup and restore the whole board as a file, with a reminder every 2 hours

## Tech
A single `index.html` on GitHub Pages, with Firebase Firestore for data and Firebase Authentication for the group login.

The `firebaseConfig` in the code is public by design, and the key only works from this site. The password is not stored in the repo.
