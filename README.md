# H3Board

A live project board for our final apprenticeship exam: plan the tasks, split the work and follow progress together in real time.

![Kanban: tasks as cards in four status columns](screenshots/kanban.png)

*Kanban: drag tasks between the four status columns. All screenshots show a demo board with sample data.*

**Live:** https://casperjensen101.github.io/h3board/ (login required)

## More screenshots
**Time plan:** the day by the hour for each person, with the workload split below.

![Time plan: one row per person with tasks as bars across the day, and a workload chart](screenshots/tidsplan.png)

**Notes:** progress, problems and decisions for every day, with unsolved problems one click away.

![Notes: a list of notes grouped by day, with a box for writing a new note](screenshots/noter.png)

**Export:** the time plan as a grid, or the logbook, with a live preview. Copy it into Google Docs or save it as a PDF.

![Export: a dialog with options on the left and a preview of the time plan grid on the right](screenshots/eksport.png)

## Highlights
- **Kanban and time plan:** drag tasks between columns, or plan them by the hour
- **Workload overview:** see if the work is evenly shared
- **Live sync:** changes show up for everyone instantly, with a shared history log
- **Logbook export:** copy the plan straight into Word or Google Docs
- **Backup and restore:** the whole board in one file

## Built with
A single `index.html` on GitHub Pages, with Firebase Firestore for data and Firebase Authentication for login. No build step and no server to run.

The Firebase config in the code is public by design and only works from this site. The password is never stored in the repo.
