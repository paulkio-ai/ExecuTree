# ExecuTree

ExecuTree is a single-file assignment planner that visualizes classes, optional
skills, and assignments as a growing tree. Complete assignments to earn progress
levels and badges.

## Run

Open [`index (1).html`](<index (1).html>) in a modern web browser. No build step
or package installation is required.

The app saves data in the browser's local storage on the current device. If the
browser's site data is cleared, this local copy is removed.

## Features

- Organize assignments by class and optional skill.
- Add due dates, notes, checklists, and rewards; optionally complete assignments
  in order.
- Track progress, earn badges, and print the tree and assignment checklist as a
  PDF.
- Use ambient music and record personal distractions and plans in “Attentional
  Black Holes.”
- Share a live tree with a parent or helper and set family rewards when running
  in the Claude app.

## Claude app integration

When the app is hosted in the Claude app and you are signed in, it can sync the
tree to your account and enable family sharing. Family links let recipients
view the shared tree and set rewards; only share a link with people you trust.
Opening the file directly in a browser still supports local use, but account
sync and family sharing require the Claude app integration.

PDF export uses jsPDF loaded from a CDN when needed, so an internet connection
is required to create a PDF. The page also loads its fonts from Google Fonts.