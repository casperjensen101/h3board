# H3Board

A live project board for our final apprenticeship exam: plan the tasks, split the work and follow progress together in real time.

<img width="1228" height="776" alt="H3Board" src="https://github.com/user-attachments/assets/bd2c80df-3e05-4670-b6d2-e67170b6d60d" />

**Live:** https://casperjensen101.github.io/h3board/ (login required)

## Highlights
- **Kanban and time plan:** drag tasks between columns, or plan them by the hour
- **Workload overview:** see if the work is evenly shared
- **Live sync:** changes show up for everyone instantly, with a shared history log
- **Logbook export:** copy the plan straight into Word or Google Docs
- **Backup and restore:** the whole board in one file

## Built with
A single `index.html` on GitHub Pages, with Firebase Firestore for data and Firebase Authentication for login. No build step and no server to run.

The Firebase config in the code is public by design and only works from this site. The password is never stored in the repo.
